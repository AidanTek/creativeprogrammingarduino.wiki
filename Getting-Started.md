Now that installation is complete, we can check everything is working as expected by loading a program onto the Arduino.

The Arduino is a self-contained computer with a small amount of memory included onboard, part of this memory is used to store the program. This means that once you have loaded a program onto the Arduino, you no longer need your computer to be connected in order for the Arduino to run the code as it is retained in memory.

A program created for Arduino is called a "Sketch" and is written in a language closely related to C++. Don't let this put you off because the Arduino language contains plenty of simplifications, shortcuts and generally human readable commands!

Let's get started by doing the initiation that everyone starting Arduino must go through, Blink!

* Open the Arduino IDE software
* Connect the Arduino Uno hardware to your computer with the USB cable - you should see some lights come on as the USB will provide power
* We need to tell the Arduino IDE what kind of hardware it is working with (there is a big family to choose from!) and also how it is connected to the computer
  * Click on the **Tools** drop down menu and hover the mouse pointer over **Board:**. From this menu, make sure Arduino/Genuino Uno is selected
  * Click on the **Tools** drop down menu again and now hover over the **Port** menu. There should be a USB option highlighted that shows a connection to the Arduino, make sure it is selected.

Now we will load an example program on to the Arduino

* Navigate to the **File** and hover over **Examples**. In **01.Basics** you will find a sketch called **Blink**, select it and it should load in a new window (my sketch may look a little different to yours but it is the same thing!):

![blink](https://electricnoodlebox.files.wordpress.com/2018/08/blink.png)

* Let's go ahead an load the sketch onto the Arduino Uno, do this by clicking the big arrow button at the top left of the window ![uploadarrow](https://electricnoodlebox.files.wordpress.com/2018/08/uploadarrow.png)
* You should see a brief progress bar in the IDE and some LED activity on the Arduino Uno as the sketch uploads
* Once the upload is complete, take a look at the Arduino - there is a built in LED that you can program which is connected to digital pin 13, this should now be blinking on and off at a regular interval. Success!

### Modify Blink

Now it is time to get your hands dirty with your first bit of hacking! 

The Blink sketch is a typical Arduino program. It has two main sections named "void setup()" and "void loop()" - every Arduino sketch needs to have these sections in order to work at all. 

* **setup()** is a section of code that will run once when the Arduino is powered on or reset, it is typically used to set up hardware or initialise things. 
* **loop()** is the main program. As the name suggests, this section of code will loop forever until the Arduino is powered off or reset. 

Let's just concentrate on loop() for now - 

```cpp
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);                       // wait for a second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);                       // wait for a second
}
```

There are two commands in loop(), digitalWrite() and delay(). 
* digitalWrite() is used to tell any of Arduino's 13 digital pins to be either "on" or "off" - in terms of voltage this is "HIGH" or "LOW". As the comments hightlight in the sketch, digitalWrite(LED_BUILTIN, HIGH); tells Arduino to turn the LED on by making the pin it is connected to go to a high voltage, and off by setting it to low voltage.
* delay() is a command that is used to tell Arduino to pause everything for a set amount of time in milliseconds (there are 1000ms in one second) - without using delay() the Arduino will carry out commands as fast as it possibly can, but delay() also prevents the Arduino from doing anything else while it is paused.

Try changing the numbers in delay() now to change the interval the light is turned on and off - once you have made the changes upload the sketch ![uploadarrow](https://electricnoodlebox.files.wordpress.com/2018/08/uploadarrow.png) and observe the changes on the hardware.


