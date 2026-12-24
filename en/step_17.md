## Add a sound

Make a sound play when the **ice** bursts.

![ice sprite](images/ice-sprite.png){:width="80px"}

You're still working on the **ice** sprite.

## Step 1

Open the **Sounds** tab.

![The Sounds tab.](images/sounds-tab.png){:width="450px"}

## Step 2

Click **Choose a Sound** and pick one from the library that will work for bursting **ice**.

![Choosing a sound.](images/sounds-choose.png){:width="250px"}

## Step 3

In the **Code** tab, add a `start sound`{:class="block3sound"} block and choose your sound.

Then add a `wait`{:class="block3control"} block set to `0.05`{:class="block3control"} seconds.

```blocks3
when I start as a clone
wait until <touching (puck v)?>
+start sound (pop v)
+wait (0.05) seconds
delete this clone
```

## Now run your code

Click the **green flag** and shoot the **puck** at the **ice**. Check that your sound plays when the **puck** hits the **ice**.
