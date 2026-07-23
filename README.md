# Buzzer-happy-birthday-song
// Pin where the buzzer is connected
int buzzer = 8;

// Define note frequencies
#define NOTE_C4  262
#define NOTE_D4  294
#define NOTE_E4  330
#define NOTE_F4  349
#define NOTE_G4  392
#define NOTE_A4  440
#define NOTE_AS4 466
#define NOTE_C5  523
#define NOTE_A5  880

// Melody for "Happy Birthday"
int melody[] = {
  NOTE_C4, NOTE_C4, NOTE_D4, NOTE_C4, NOTE_F4, NOTE_E4,
  NOTE_C4, NOTE_C4, NOTE_D4, NOTE_C4, NOTE_G4, NOTE_F4,
  NOTE_C4, NOTE_C4, NOTE_C5, NOTE_A4, NOTE_F4, NOTE_E4, NOTE_D4,
  NOTE_AS4, NOTE_AS4, NOTE_A4, NOTE_F4, NOTE_G4, NOTE_F4
};

// Duration of each note (milliseconds)
int noteDurations[] = {
  250, 250, 500, 500, 500, 1000,
  250, 250, 500, 500, 500, 1000,
  250, 250, 500, 500, 500, 500, 1000,
  250, 250, 500, 500, 500, 1000
};

void setup() {
  // Nothing needed in setup
}

void loop() {
  for (int i = 0; i < 26; i++) {
    int noteDuration = noteDurations[i];
    tone(buzzer, melody[i], noteDuration);

    // Pause between notes
    int pauseBetweenNotes = noteDuration * 1.3;
    delay(pauseBetweenNotes);

    // Stop the tone
    noTone(buzzer);
  }

  // Wait 2 seconds before repeating the song
  delay(2000);
}
