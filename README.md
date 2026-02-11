Code for Arduino

#include <HX711.h>
#include <Servo.h>
#include <Adafruit_NeoPixel.h>

// ========== PINOUT ==========
const int HX_SCK = 3, HX_DT = 2;
const int NEO_PIN = 10;
const int VIBRA_PIN = 8;
const int SERVO_L = 7, SERVO_R = 5;
const int NUM_LEDS = 70;

// ========== OGGETTI ==========
HX711 scale;
Servo servoLeft, servoRight;
Adafruit_NeoPixel pixels(NUM_LEDS, NEO_PIN, NEO_GRB + NEO_KHZ800);

// ========== VARIABILI GLOBALI ==========
float calFactor = 553.0; 
float tareWeight = 0.0;
float lastWaterWeight = 0.0; // Peso dell'acqua corrente
float removedWeightRef = 0.0; // Peso del "vuoto"

// Obiettivi
float totalDrunk = 0.0;
float goalML = 100.0;
int progressPct = 0;
bool half = false;
bool tip1 = false;
bool tip2 = false;
bool tip3 = false;
bool tip4 = false;

// Timer configurabili
unsigned long REMINDER_DURATION = 30000; //300000; // 5 min
unsigned long PANIC_DURATION = 60000; // 120000;    // 2 min

// Colori
uint32_t GREEN = pixels.Color(0, 150, 0);
uint32_t YELLOW = pixels.Color(200, 200, 0);
uint32_t RED = pixels.Color(200, 20, 0);
uint32_t OFF = pixels.Color(0, 0, 0);

// Servi
int centroSinistra = 90, centroDestra = 90;

// ========== SETUP ==========
void setup() {
  Serial.begin(9600);
  delay(100);

  // Init Bilancia
  scale.begin(HX_DT, HX_SCK);
  scale.set_scale(calFactor);
  scale.tare();

  // Init Servi
  servoLeft.attach(SERVO_L); 
  servoRight.attach(SERVO_R); 
  resetEars();

  // Init Vibra e LED
  pinMode(VIBRA_PIN, OUTPUT); 
  digitalWrite(VIBRA_PIN, LOW);
  pixels.begin(); 
  pixels.setBrightness(100); 
  pixels.show();

  Serial.println("H2meow | LINEAR MODE STARTED");
}

// ========== LOOP PRINCIPALE (SEQUENZIALE) ==========
void loop() {
  
  // 1. FASE DI ATTESA START
  waitForStartCommand();

  // 2. FASE DI TARA (Bicchiere Vuoto)
  performCalibration();

  // 3. FASE RIMozione (Per riempimento iniziale)
  waitForCupRemoval();

  // 4. FASE RIEMPIMENTO (Attesa bicchiere pieno)
  waitForRefill();

  // 5. FASE MONITORAGGIO BEVUTA (Ciclo principale)
  // Questa funzione contiene un ciclo interno che dura finché non raggiungi il goal
  monitorDrinkingSession(); 

  // 6. GOAL RAGGIUNTO
  celebrateGoal();
  
  // Reset per ricominciare
  resetSystem();
}

// ==================================================
//              FUNZIONI DELLE FASI
// ==================================================

// --- FASE 1: ATTESA START ---
void waitForStartCommand() {
  Serial.println("STATUS|0|IDLE");
  Serial.println(">> Attendi comando START o GOAL...");
  
  bool receivedStart = false;

  // Rimani qui finché non abbiamo ricevuto START
  while (!receivedStart) {
    
    // --- MODIFICA FONDAMENTALE ---
    // Invece di 'if', usiamo 'while' per leggere TUTTI i messaggi in coda
    // prima di fare qualsiasi altra cosa o pausa.
    while (Serial.available() > 0) {
      
      String cmd = Serial.readStringUntil('\n');
      cmd.trim(); // Pulisce spazi e caratteri sporchi
      
      // DEBUG: Vediamo tutto quello che arriva
      if (cmd.length() > 0) {
        Serial.print("RX BUFFER: "); Serial.println(cmd);
      }

      // 1. GESTIONE GOAL
      // Usa startsWith perché il comando ha i numeri dopo
      if (cmd.startsWith("GOAL")) {
        parseSettings(cmd);
      }
      
      // 2. GESTIONE START
      // Se arriva START, segniamo che siamo pronti a partire,
      // MA continuiamo a leggere il buffer nel caso ci siano altri GOAL dopo!
      else if (cmd == "START") {
        Serial.println(">> START RICEVUTO (Partenza imminente...)");
        receivedStart = true;
      }
    }
    
    // Solo quando il buffer è vuoto facciamo una piccola pausa
    delay(50);
  }
  
  // Usciti dal while, significa che abbiamo ricevuto START.
  Serial.println(">> AVVIO SESSIONE!");
}

// --- FASE 2: CALIBRAZIONE ---
void performCalibration() {
  Serial.println("STATUS|0|TARE_WAIT");
  Serial.println(">> Posiziona bicchiere vuoto.");
  
  // Aspetta che il peso sia stabile sopra i 50g
  bool stable = false;
  unsigned long stableStart = 0;
  
  while (!stable) {
    float w = scale.get_units(1);
    if (w > 50.0) {
      if (stableStart == 0) stableStart = millis();
      if (millis() - stableStart > 3000) stable = true; // Stabile per 3 sec
    } else {
      stableStart = 0; // Reset se togli o vibra troppo
    }
    delay(100);
  }

  Serial.println("STATUS|0|TARING");
  Serial.println(">> Taring in corso...");
  scale.tare(20); // Tara precisa
  tareWeight = 0; // Dopo tara, il peso attuale è 0
  delay(1000);

  // --- STAMPA DI RIEPILOGO dati utente ---
  Serial.println("================================");
  Serial.println(">> TARA COMPLETATA CON SUCCESSO");
  Serial.print(">> OBIETTIVO (Goal): "); Serial.print(goalML); Serial.println(" mL");
  Serial.print(">> TIMER AVVISO (Freq): "); Serial.print(REMINDER_DURATION / 60000); Serial.println(" min");
  Serial.print(">> TEMPO PANIC: "); Serial.print(PANIC_DURATION / 60000); Serial.println(" min");
  Serial.println("================================");
}

// --- FASE 3: RIMOZIONE BICCHIERE ---
void waitForCupRemoval() {
  Serial.println("STATUS|0|REMOVED");
  Serial.println(">> Rimuovi bicchiere per riempirlo.");

  bool removed = false;
  while (!removed) {
    float w = scale.get_units(1);
    // Se scende sotto -5 (perché abbiamo tarato col bicchiere sopra)
    if (w < -5.0) {
      delay(1000); // Debounce brutale
      if (scale.get_units(5) < -5.0) {
        removedWeightRef = scale.get_units(10); // Salviamo il valore del "tutto vuoto"
        removed = true;
      }
    }
    delay(100);
  }
  Serial.println(">> Bicchiere rimosso.");
}

// --- FASE 4: ATTESA RIEMPIMENTO ---
void waitForRefill() {
  Serial.println("STATUS|0|PUT_AGAIN");
  Serial.println(">> Riempi e rimetti bicchiere.");

  bool refilled = false;
  unsigned long stableRefillTimer = 0;

  while (!refilled) {
    float w = scale.get_units(1);
    // Controllo se il peso è tornato (delta rispetto al vuoto > 20g)
    float delta = w - removedWeightRef;

    if (delta > 20.0) {
      if (stableRefillTimer == 0) stableRefillTimer = millis();
      // Deve stare fermo per 3 secondi
      if (millis() - stableRefillTimer > 3000) {
        lastWaterWeight = w; 
        refilled = true;
      }
    } else {
      stableRefillTimer = 0;
    }
    
    // Debug output ogni tanto
    static unsigned long t = 0;
    if (millis() - t > 500) {
       Serial.print("DEBUG FILL | W: "); Serial.println(w);
       t = millis();
    }
    delay(100);
  }
  Serial.println(">> Acqua rilevata. Inizio monitoraggio.");
}

// --- FASE 5: MONITORAGGIO (IL CUORE DEL PROGRAMMA) ---
// --- FASE 5: MONITORAGGIO (VERSIONE DEBUG & BLINDATA) ---
void monitorDrinkingSession() {
  Serial.println("STATUS|0|DRINKING_MEASURE");
  Serial.println(">> MONITORAGGIO ATTIVO. Bevi pure.");
  
  unsigned long lastDrinkTime = millis();
  bool cupIsLifted = false;
  bool sessionActive = true;

  // Variabile per evitare spam sulla seriale
  unsigned long lastDebugPrint = 0;

  while (sessionActive) {
    unsigned long now = millis(); 
    
    // Lettura MEDIA Veloce (3 letture) invece di 1 sola per stabilità
    float currentRaw = scale.get_units(3); 
    float netWeight = currentRaw - removedWeightRef;

    // DEBUG CICLICO (Ogni 3 secondi ti dice cosa legge, così capiamo se è bloccato)
    if (now - lastDebugPrint > 3000) {
      Serial.print("[Heartbeat] Net: "); Serial.print(netWeight);
      Serial.print(" | Lifted: "); Serial.println(cupIsLifted);
      lastDebugPrint = now;
    }

    // --- MACCHINA A STATI SEMPLIFICATA ---

    if (!cupIsLifted) {
      // STATO: BICCHIERE SUL TAVOLO
      // Se il peso scende sotto la soglia (es. 10g), significa che l'hai alzato
      if (netWeight < 10.0) {
        Serial.println(">> Cup Lifted (Rimosso)");
        cupIsLifted = true;
        setAllLeds(OFF); 
        delay(500); // Debounce fisico: aspetta che tu l'abbia presa bene
      }
    } 
    else {
      // STATO: BICCHIERE IN MANO
      // Se il peso torna sopra una soglia sicura (es. 30g)
      if (netWeight > 30.0) {
        Serial.println(">> Cup Returned... Stabilizzazione (2s)...");
        
        delay(3000); // Aspetta che l'acqua si fermi
        
        // Rileggiamo il peso STABILE
        float stableWeight = scale.get_units(10);
        float diff = stableWeight - lastWaterWeight;

        Serial.print("DEBUG | Old: "); Serial.print(lastWaterWeight);
        Serial.print(" | New: "); Serial.print(stableWeight);
        Serial.print(" | Diff: "); Serial.println(diff);

        // Analisi Differenza
        if (diff < -10.0) {
          // BEVUTA
          float drunkAmount = lastWaterWeight - stableWeight;
          // Correzione errori di calcolo se beve "troppo"
          if (drunkAmount > lastWaterWeight + 20) drunkAmount = lastWaterWeight;
          
          totalDrunk += drunkAmount;
          Serial.print(">> SIP CONFIRMED: "); Serial.println(drunkAmount);
          
          flashGreen();
          lastDrinkTime = millis(); 
          lastWaterWeight = stableWeight;
        } 
        else if (diff > 10.0) {
          // REFILL
          Serial.print(">> REFILL DETECTED: +"); Serial.println(diff);
          lastDrinkTime = millis();
          lastWaterWeight = stableWeight;
        }
        else {
           // RUMORE (diff tra -10 e 10)
           Serial.println(">> Variazione trascurabile.");
           // Se è solo rumore, aggiorniamo comunque il peso corrente per evitare deriva?
           // Meglio di no, teniamo il vecchio riferimento valido.
        }

        cupIsLifted = false; // Torna allo stato "Sul tavolo"
        
        // Calcolo percentuale
        progressPct = constrain((int)(totalDrunk / goalML * 100), 0, 100);
        if(half==false){
          if(progressPct>=50){
            Serial.println("HALF_DONE");
            half=true;
          }
        }
        
        if(tip1==false){
          if(now>=10000){
            Serial.println("TIP1");
            tip1 = true;
          }
        }
          
        
        if(tip2==false){
          if(now>=20000){
            Serial.println("TIP2");
            tip2 = true;
          }
        }

        if(tip3==false){
          if(now>=75000){
            Serial.println("TIP3");
            tip3 = true;
          }
        }

        if(tip4==false){
          if(now>=90000){
            Serial.println("TIP4");
            tip4 = true;
          }
        }

        // --- AGGIUNTA PER PROTOPIE ---
        Serial.print("PERCENT||"); Serial.println(progressPct); // Manda "PERCENT|43"
        // -----------------------------

        Serial.print("STATUS|"); Serial.print(progressPct); Serial.println("|DRINKING_MEASURE");
        
        if (progressPct >= 100) {
          Serial.println("RESULT_WIN");
          sessionActive = false;
          break; 
        }
      }
    }

    // --- GESTIONE TIMERS ---
    now = millis(); // Aggiorna tempo dopo i delay
    
    if (!cupIsLifted) {
      unsigned long timeSinceDrink = now - lastDrinkTime;
      // Protezione overflow
      if (now < lastDrinkTime) timeSinceDrink = 0; 
      
      if (timeSinceDrink > (REMINDER_DURATION + PANIC_DURATION)) {
        // Evita di stampare PANIC mille volte al secondo
        static unsigned long lastPanicPrint = 0;
        if (now - lastPanicPrint > 3000) {
           Serial.println("STATUS|" + String(progressPct) + "|PANIC");
           lastPanicPrint = now;
        }
        alarmPanic(now);
      } 
      else if (timeSinceDrink > REMINDER_DURATION) {
        static unsigned long lastRemPrint = 0;
        if (now - lastRemPrint > 6000) {
           Serial.println("STATUS|" + String(progressPct) + "|REMINDER");
           lastRemPrint = now;
        }
        setAllLeds(YELLOW);
      } 
    }

    // --- RESET COMANDO ---
    if (Serial.available()) {
      String cmd = Serial.readStringUntil('\n');
      cmd.trim();
      if (cmd == "RESET") return; 
    }
    
    // Niente delay(100) qui perché scale.get_units(3) già impiega del tempo
  }
}




// --- FASE 6: CELEBRAZIONE ---
void celebrateGoal() {
  Serial.println("STATUS|100|GOAL");
  Serial.println(">> GOAL RAGGIUNTO!");
  
  unsigned long startCeleb = millis();
  // Festeggia per 10 secondi o finché reset
  while (millis() - startCeleb < 10000) {
    rainbowCycle();
    if (millis() % 500 < 250) digitalWrite(VIBRA_PIN, HIGH);
    else digitalWrite(VIBRA_PIN, LOW);
    
    moveEarsHappy(); // Muovi le orecchie
    
    if (Serial.available() && Serial.readStringUntil('\n') == "RESET") break;
  }
  digitalWrite(VIBRA_PIN, LOW);
}

// ==================================================
//              UTILITIES & HELPERS
// ==================================================

void resetSystem() {
  totalDrunk = 0;
  progressPct = 0;
  resetEars();
  setAllLeds(OFF);
  Serial.println(">> SYSTEM RESET. Restarting Loop...");
  delay(1000);
}

void parseSettings(String cmd) {
  Serial.print("DEBUG PARSE INPUT: ["); Serial.print(cmd); Serial.println("]");

  // 1. Rimuovi la parola chiave "GOAL" (in qualsiasi forma: goal, GOAL, Goal...)
  // Cerchiamo il primo numero.
  String cleanParams = "";
  for (int i = 0; i < cmd.length(); i++) {
    char c = cmd.charAt(i);
    // Tieni solo numeri, virgole e punti (nel caso di decimali tipo 1.5)
    if (isDigit(c) || c == ',' || c == '.') {
      cleanParams += c;
    }
  }
  
  Serial.print("DEBUG NUMERI PULITI: ["); Serial.print(cleanParams); Serial.println("]");
  // Ora cleanParams dovrebbe essere "1,1,10" (oppure "1.5,1,10")

  // 2. Trova le virgole nella stringa pulita
  int comma1 = cleanParams.indexOf(',');
  int comma2 = cleanParams.indexOf(',', comma1 + 1);

  if (comma1 == -1 || comma2 == -1) {
    Serial.println("ERR: Virgole mancanti nel comando!");
    return;
  }

  // 3. Estrazione stringhe
  String sLitri = cleanParams.substring(0, comma1);
  String sOre = cleanParams.substring(comma1 + 1, comma2);
  String sFreq = cleanParams.substring(comma2 + 1);

  Serial.print("DEBUG SUBSTRINGS: L="); Serial.print(sLitri);
  Serial.print(" H="); Serial.print(sOre);
  Serial.print(" M="); Serial.println(sFreq);

  // 4. Conversione
  float valLitri = sLitri.toFloat();
  float valOre = sOre.toFloat();
  int valFreq = sFreq.toInt();

  // 5. Assegnazione Variabili Globali
  if (valLitri > 0) goalML = valLitri * 1000.0;
  // if (valOre > 0) ... (se vuoi usarlo)
  
  if (valFreq > 0) {
    REMINDER_DURATION = (unsigned long)valFreq * 1000;// * 60000; // ROSSO
    PANIC_DURATION = 120000; // Default
  }

  Serial.println("-------------------------");
  Serial.print(">> GOAL IMPLICITO: "); Serial.println(goalML);
  Serial.print(">> REMINDER: "); Serial.println(REMINDER_DURATION);
  Serial.println("-------------------------");
}

// --- LEDS & FEEDBACK ---
void setAllLeds(uint32_t color) {
  for(int i=0; i<NUM_LEDS; i++) pixels.setPixelColor(i, color);
  pixels.show();
}

void flashGreen() {
  for(int k=0; k<3; k++) {
    setAllLeds(GREEN);
    delay(200);
    setAllLeds(OFF);
    delay(200);
  }
}

void alarmPanic(unsigned long t) {
  // Lampeggio Rosso Veloce
  if ((t / 200) % 2 == 0) {
    setAllLeds(RED);
    Serial.println("NOTIF");
  }
  else setAllLeds(OFF);
  
  // Vibrazione pulsante
  if ((t / 200) % 2 == 0) digitalWrite(VIBRA_PIN, HIGH);
  else digitalWrite(VIBRA_PIN, LOW);
}

void rainbowCycle() {
  static uint16_t j = 0;
  for(int i=0; i< NUM_LEDS; i++) {
    pixels.setPixelColor(i, Wheel(((i * 256 / NUM_LEDS) + j) & 255));
  }
  pixels.show();
  j++;
}

uint32_t Wheel(byte WheelPos) {
  WheelPos = 255 - WheelPos;
  if(WheelPos < 85) return pixels.Color(255 - WheelPos * 3, 0, WheelPos * 3);
  if(WheelPos < 170) {
    WheelPos -= 85;
    return pixels.Color(0, WheelPos * 3, 255 - WheelPos * 3);
  }
  WheelPos -= 170;
  return pixels.Color(WheelPos * 3, 255 - WheelPos * 3, 0);
}

// --- EAR MOVEMENT ---
void resetEars() {
  servoLeft.attach(SERVO_L); servoRight.attach(SERVO_R);
  servoLeft.write(centroSinistra); servoRight.write(centroDestra);
  delay(200);
  servoLeft.detach(); servoRight.detach(); // Stacca per non consumare corrente
}

void moveEarsHappy() {
  // Movimento semplice bloccante dentro il loop di festa
  servoLeft.attach(SERVO_L); servoRight.attach(SERVO_R);
  servoLeft.write(centroSinistra + 20); servoRight.write(centroDestra - 20);
  delay(100);
  servoLeft.write(centroSinistra - 20); servoRight.write(centroDestra + 20);
  delay(100);
}
