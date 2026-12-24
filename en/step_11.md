## Clone the ice

Make a clone of the ice cube.

![ice sprite](images/ice-sprite.png){:width="80px"}

## Step 1

Click on the **ice** sprite.

## Step 2

In the **Code** tab, add a green flag and set its `x` and `y` starting positions.

```blocks3
when green flag clicked
go to x: (139) y: (-120)
```

## Step 3

Add a `create clone`{:class="block3control"} block and then `change y`{:class="block3motion"} by `45`{:class="block3motion"}.

```blocks3
when green flag clicked
go to x: (139) y: (-120)
+create clone of (myself v)
+change y by (45)
```

## Now run your code

Click the **green flag** and check that a second **ice** cube appears above the first.

> [!TIP]
>
> If the **ice** cubes overlap or are too far apart, change the number in the `change y`{:class="block3motion"} block to suit the size of your sprite.

![Two ice cubes on the stage, one above the other, with the player and stick.](images/step-11.png){:width="450px"}
