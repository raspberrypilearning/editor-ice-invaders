## Burst effect

Give the **ice** a burst as it disappears.

![ice sprite](images/ice-sprite.png){:width="80px"}

You're still working on the **ice** sprite.

## Step 1

Add a `change effect by`{:class="block3looks"} block set to `fisheye` and `200`{:class="block3looks"}.

```blocks3
when I start as a clone
wait until <touching (puck v)?>
start sound (pop v)
+change [fisheye v] effect by (200)
wait (0.05) seconds
delete this clone
```

## Step 2

Change the size — you can make the **ice** bigger by changing the number.

```blocks3
wait until <touching (puck v)?>
start sound (pop v)
change [fisheye v] effect by (200)
+change size by (20)
wait (0.05) seconds
delete this clone
```

## Now run your code

Click the **green flag** and shoot the **puck** at the **ice**. Check that you are happy with the burst effect.

![The ice grows and distorts before it disappears when the puck hits it.](images/step-18.gif){:width="450px"}
