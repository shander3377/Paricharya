# Paricharya

Paricharya is a voice-control prototype for a hospital bed mechanism. The browser recognises a spoken phrase and sends an open or close request to an ESP controller.

## Trying the interface

1. Run `python -m http.server 8000` in the project folder and open [the local page](http://localhost:8000/) in a browser that supports speech recognition.
2. Enter the ESP controller's local IP address when prompted.
3. Select **Tap to Speak**, allow microphone access and say “open” or “close”. The page displays the transcript. It also recognises phrases such as “khul ja” and “band”.

## Connecting the controller

[index.html](index.html) sends an HTTP request to `/command?action=open` or `/command?action=close`. The [Arduino sketch](bed_arduino_code_final_toilet_thing_it_works.ino) uses the Servo library and reads newline-terminated serial input at 9600 baud.

The ESP firmware that translates HTTP requests to serial input is not included. The command displayed on the page indicates what the browser recognised. It does not confirm that the mechanism moved.
