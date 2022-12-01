# Detecting Joystick Controls

I have used the [Piborg Gamepad](https://github.com/piborg/Gamepad) as it provides the basic abstraction to connect custom mapped gamepads, along with a slight focus on video games consoles.
It can detect the state of all buttons and the axis, e.g. on a PlayStation pad including the d-pad and the analog stick. And it provides different programming models how to access the gamepad state, e.g. with event listeners that trigger callbacks, or a continuous loop that gets the state of all buttons.

Below, I tried creating the code widgets separately for each requirement and tried to explain as much as I can after understanding it.

## Button Configuration

The first part of using this library includes the importing, and then setting up variables for the buttons of the chosen gamepad. They have already defined the gamepad configurations. So I took the defined button names from this file for the specific gamepad and then translated into the meaningful names. Here is my mapping for accessing the PS4 joysticks, the digital pad, and some buttons:

```python
import lib.Gamepad as Gamepad

# Gamepad settings
gamepadType = Gamepad.PS4

# Axis
joystickSpeed = 'LEFT-Y' #Left Rover Button in Joystick
joystickSteering = 'RIGHT-X' #Right Rover Button in Joystick

digital_x = 'DPAD-X'
digital_y = 'DPAD-Y'

# Button
button_ps = 'PS'
button_triangle = "TRIANGLE"
```

## Controller Connection

With the button setup completed, I wrote a wait for a method that waits for a gamepad to get connected. Once this condition is true, this will create a gamepad object that is instantiated with the configuration. This code looks as follows:

```python
def wait_for_gamepad():

  # Wait for a connection
  if not Gamepad.available():
    log_to_stdout_and_mqtt('Please connect your gamepad...')
    while not Gamepad.available():
      time.sleep(1.0)

  gamepad = gamepadType()
  return gamepad

```

## Detecting Gamepad Button Presses

The next step is to start the main loop of the program that will continually check the button state. I decided to use a simple loop that continually polls the buttons and executes some commands.

```python
def main_loop(gamepad)
  pollInterval = 0.01
  gamepad.startBackgroundUpdates()
  try:
    while gamepad.isConnected():
      if gamepad.beenPressed(button_triangle):
        log_to_stdout("Triangle Button is Pressed")

        # Sleep for our polling interval
        time.sleep(pollInterval)
  finally:
    # Ensure the background thread is always terminated when we are done
    gamepad.disconnect()
```

This method does a couple of things:

- The `pollInterval` determines how often per second the button states will be checked
- The complete button detection logic is enclosed in a `try...catch` block, mainly as a safeguard to release the gamepad if something goes wrong - alternatively we can define a custom context manager to handle the setup and teardown phases
- A gamepads button state are checked with the `beenPressed()` method, which gets an argument of the earlier defined button layout. As shown here, we can use `if` statements to check their state, and then execute some command
- At the end of the loop, a `sleep` command is issued with the defined `pollInterval`

## Detecting the Digital and Analog Axis

During the button setup, we already defined custom names for the analog joysticks and the d-pad. Then, inside the main loop, we can detect their state as shown:

```python
def main_loop(gamepad)
  #...
  try:
    while gamepad.isConnected():
      # ...
      speed = - gamepad.axis(joystickSpeed)
      steering = - gamepad.axis(joystickSteering)

      command = gamepad.axis(digital_x)

      log_to_stdout(f'Speed {speed}')
      log_to_stdout(f'Steering {steering}')

      engine_move(speed, steering, command)

      time.sleep(pollInterval)
  finally:
    # Ensure the background thread is always terminated when we are done
    gamepad.disconnect()
```

To access the gamepad values, we can use the `axis()`
 method and pass the button name. The values are floats of different granularly: For the d-pad buttons, its either `0.0`or `1.0` but for the analog sticks, it’s a positive or negative 16-bit number with a maximum absolute value of `32.756`

## Fine Tuning the Controls

This step is heavily dependent on the particular robots’ behavior. 

I have assumed the case where robot continually listens for commands, processes them, and quits the command after 300ms of inactivity from the sender site. This means that the sender needs to continuously send the position of the joystick in order to let the robot only move when either is actually pressed.

```python
def main_loop(gamepad)
  #...
  try:
    while gamepad.isConnected():
      if (mode == MOVE_MODE):
        speed = -gamepad.axis(joystickSpeed)
        steering = -gamepad.axis(joystickSteering)

        if((speed != 0.0 or steering != 0.0) and not isStopped):
          last_speed = speed
          last_steeering = steering
          engine_move(speed, steering)
        else:
          isStopped = True

      time.sleep(pollInterval)
  finally:
    # Ensure the background thread is always terminated when we are done
    gamepad.disconnect()
```