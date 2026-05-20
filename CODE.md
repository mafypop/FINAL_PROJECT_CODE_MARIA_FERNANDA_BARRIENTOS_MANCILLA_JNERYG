# ROBOTICS PROJECT CODE
### MARÍA FERNANDA BARRIENTOS MANCILLA 
### NEPTUN CODE: JNERYG

1. **INTRODUCTION** 

This project is a simple Simon Says memory game made by Arduino. The game challenges the player to memorize and repeat a sequence of flashing lights and distinct audio tones by pressing the corresponding color_coded push buttons. It starts simple , but with each successful round, the game levels up , adding a new step to the pattern to increase the difficulty. 

**Visuals & Input:** 4 bright LEDs paired with 4 responsive push buttons.
**Dual Buzzers:** A custom audio system that outputs unique sound frequencies for each color, as well as victory and defeat soundscapes.
**A Servo Motor:** Acts as a physical feedback mechanism, moving dynamically to signal game status.


2. **CODE EXPLANATION**

```
cpp
#include <Servo.h>
```

-***This line imports the Servo library , it allows the Arduino to control a servo motor easily***

```
#define BUZZER1   10
#define BUZZER2   12
#define SERVO_PIN 11
```
-***Here we define the pins used for the buzzer , and teh servo motor pin***

```
#define RED    (1<<0)
#define GREEN  (1<<3)
#define BLUE   (1<<1)
#define YELLOW (1<<2)
```
-***These lines create binary values for each LED color***

```
#define ROUNDS_TO_WIN    12
#define ENTRY_TIME_LIMIT 3000
```
-***12 are how many rounds the player needs to win and the time limit to press a button***

```
const byte LED_PINS[] = {3, 9, 5, 7};
const byte BTN_PINS[] = {2, 8, 4, 6};
const byte MASKS[]    = {RED, GREEN, BLUE, YELLOW};
const int  FREQS[]    = {1136, 568, 851, 638};
```
-***These are arrays that store important values , like the LED pin numbers , button pin numbers , LED masks and the sound frequencies for each button***

```
// Bee Gees melody
int melody[] = {
  392,440,0,523,0,0,392,0,0,0,
  330,0,294,330,392,0,
  294,330,0,392,0,0,
  294,0,330,0,392,0,440,0,523,0
};
```
-***This array stores musical notes for the Bee Gees melody , 0 is silence***

```
Servo servo;

byte board[32];
byte round_ = 0;

bool battleMode = false;
```
-***These variables are used across the whole program: servo controls the servo motor , board stores the sequence of moves , round the current round number and battle mode checks if battle mode is active***

```
void setup() {
```
-***This function only runs once when the Arduino starts***

```
  servo.attach(SERVO_PIN);
  ```
  -***Connects the servo object to the servo pin***

```
  for (int i = 0; i < 4; i++) {
    pinMode(LED_PINS[i], OUTPUT);
    pinMode(BTN_PINS[i], INPUT_PULLUP);
  }
  ```
  -***This loops sets the LEDS as outputs and sets buttons as inputs , when we use INPUT_PULLUP means the buttons work in reverse , if they are pressed it means LOW , and if they are not pressed it means HIGH***

  ```
  pinMode(BUZZER1, OUTPUT);
  pinMode(BUZZER2, OUTPUT);
```
-***Sets the two buzzers as outputs***
  
  ```
  // Secret Bee Gees mode
  if (checkBtn() == YELLOW) {
    play_beegees();
  }
  ```
  -***This is like an extra easter egg , because if you press the yellow button the Bee Gee melody starts playing***

```
  // Battle mode activation
  if (checkBtn() == GREEN) {

    battleMode = true;

    setLEDs(GREEN);
    toner(GREEN, 150);

    setLEDs(RED | BLUE | YELLOW);

    while (checkBtn());
  }

  play_winner();

  servo.write(90);
}
```
-***Then here if the green button is pressed th Battle mode becomes active***

```

void loop() {

  attract();

  setLEDs(RED | GREEN | BLUE | YELLOW);

  servo.write(90);

  delay(1000);

  setLEDs(0);

  delay(250);

  if (battleMode) {

    play_battle();

    play_loser();

  } else {

    if (play_memory()) {
      play_winner();
    } else {
      play_loser();
    }
  }
}
```
-***After each game , this loops resets everything and starts again. attract() flashes LEDS one by one waiting for a button press. If Battle Mode is on, it runs play_battle().***

```
bool play_memory() {

  randomSeed(millis());

  round_ = 0;

  while (round_ < ROUNDS_TO_WIN) {

    addMove();

    playMoves();

    for (byte i = 0; i < round_; i++) {

      byte b = waitBtn();

      if (!b || b != board[i]) {
        return false;
      }
    }

    delay(1000);
  }

  return true;
}
```
-***This part of the code , is the logic of the game , each round it adds a new random color to the sequence (addMove()) , plays the whole sequence for the player to watch (playMoves()) , then waits for the player to repeat every move in order. If the player presses the wrong button or takes too long , it returns false , otherwise it returns true if the player survives the 12 rounds.*** 000000

```
bool play_battle() {

  round_ = 0;

  while (1) {

    byte nb = waitBtn();

    if (!nb) {
      return false;
    }

    board[round_++] = nb;

    for (byte i = 0; i < round_; i++) {

      byte b = waitBtn();

      if (!b || b != board[i]) {
        return false;
      }
    }

    delay(100);
  }

  return true;
}
```
-***In tis mode , player1 presses a button , which gets stored to the memory list. Player2 must repeat the entire list form the beginning and then add one new step. This loops forever until someone messes up.***

```
void addMove() {

  board[round_++] = MASKS[random(4)];
}

void playMoves() {

  for (byte i = 0; i < round_; i++) {

    toner(board[i], 150);

    delay(150);
  }
}
```
-***addMove() picks a random color and give it to the board.***
-***playMove() goes through the whole board array and lights up each led one by one so the player can memorize the sequence***

```
byte waitBtn() {

  long t = millis();

  while (millis() - t < ENTRY_TIME_LIMIT) {

    byte b = checkBtn();

    if (b) {

      toner(b, 150);

      while (checkBtn());

      delay(10);

      return b;
    }
  }

  return 0;
}
```
-***This keeps checking for a button to be pressed , if you press one , its going to flash and plays the tone for that color and returns which color you pressed. If time runs out without pressing a button , it returns 0.***

```
byte checkBtn() {

  for (int i = 0; i < 4; i++) {

    if (!digitalRead(BTN_PINS[i])) {
      return MASKS[i];
    }
  }

  return 0;
}
```
-***Loops through all 4 buttons. Buttons are INPUT_PULLUP so they read LOW when pressed. It´s going to return the color mask of whichever button is down , or 0 if nothing pressed***

```
void setLEDs(byte mask) {

  for (int i = 0; i < 4; i++) {

    digitalWrite(
      LED_PINS[i],
      (mask & MASKS[i]) ? HIGH : LOW
    );
  }
}
```
-***This function takes a mask value and loops through all 4 LEDS.It uses a bitwise AND to check if that color´s bit is active in the mask.If yes , the LED turns ON , if not , it turns OFF***

```
void buzz(int ms, int us_delay) {

  long t = ms * 1000L;

  while (t > us_delay * 2) {

    t -= us_delay * 2;

    digitalWrite(BUZZER1, LOW);
    digitalWrite(BUZZER2, HIGH);
    delayMicroseconds(us_delay);

    digitalWrite(BUZZER1, HIGH);
    digitalWrite(BUZZER2, LOW);
    delayMicroseconds(us_delay);
  }
}
```
-***This manually creates sound by flipping two buzzer pins in opposite states***

```
void toner(byte which, int ms) {

  setLEDs(which);

  for (int i = 0; i < 4; i++) {

    if (which == MASKS[i]) {

      buzz(ms, FREQS[i]);

      break;
    }
  }

  setLEDs(0);
}
```
-***This function plays the correct LED and the correct sound. This function combines light and audio together. It instantly turns on the LED for the chosen color using setLEDS , looks up the specific colors frequency in the MASKS array , plays the sound using buzz() , and automatically shuts the LED off when the sound ends***

```
void play_winner() {

  for (int r = 0; r < 4; r++) {

    setLEDs(
      r % 2 == 0 ?
      GREEN | BLUE :
      RED | YELLOW
    );

    for (byte x = 250; x > 70; x--) {

      for (byte y = 0; y < 3; y++) {

        digitalWrite(BUZZER2, HIGH);
        digitalWrite(BUZZER1, LOW);

        delayMicroseconds(x);

        digitalWrite(BUZZER2, LOW);
        digitalWrite(BUZZER1, HIGH);

        delayMicroseconds(x);
      }
    }
  }
}
```
-***This plays a celebration light show and an upbeat audio effect.It flashes the LEDS in alternating pairs. Simultaneously , it runs a nested loops that progressively decreases faster , creating like a siren sound effect***

```
void play_loser() {

  servo.write(0);

  for (int i = 0; i < 4; i++) {

    setLEDs(
      i % 2 == 0 ?
      RED | GREEN :
      BLUE | YELLOW
    );

    buzz(255, 1500);
  }
}
```
-***It triggers the penalty sequence when player makes a mistake. It immediately drops the servo motor down. Then, it flashes the LEDS in while playing a sad song meaning that you lost***


```
void attract() {

  while (1) {

    for (int i = 0; i < 4; i++) {

      setLEDs(MASKS[i]);

      delay(100);

      if (checkBtn()) {
        return;
      }
    }
  }
}
```
-***This only runs the initial animation with the leds, it loops infinitely , chasing the light from one LED to the next every 100 miliseconds.The moment it detects that a player has pressed any button , it terminates return so the game can start.***

```
void play_beegees() {

  setLEDs(YELLOW);

  toner(YELLOW, 150);

  setLEDs(RED | GREEN | BLUE);

  while (checkBtn());

  setLEDs(0);

  delay(1000);

  digitalWrite(BUZZER1, LOW);

  byte led = 0;

  while (!checkBtn()) {

    for (int n = 0; n < 32; n++) {

      setLEDs(MASKS[led++ & 3]);

      tone(BUZZER2, melody[n], 115);

      delay(115 * 1.3);

      noTone(BUZZER2);
    }
  }
}
```
-***This es only the Easter egg mode.***





