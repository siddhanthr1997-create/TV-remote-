Samsung Voice Remote
====================

Voice and button remote for a Samsung TV, using your phone's IR blaster.

To build:
1. Install Android Studio.
2. File > Open, and choose this SamsungVoiceRemote folder. Let Gradle sync.
3. Plug in your phone (USB debugging on) and press Run.

To use:
- Point the top edge of the phone (where the IR blaster is) at the TV.
- Tap "Tap and speak" and say a command, or turn on "Keep listening".
- Commands: power / turn off, volume up / down, mute, channel up / down,
  source, menu, home, up, down, left, right, ok, back, exit.
- The buttons below do the same thing by touch.

Notes:
- Voice listening only works while the app is on screen.
- If a button does nothing, your TV model may use slightly different codes.
  Edit the values in IrCodes.kt.
