## Place the puck

Make the puck follow the stick.

![puck sprite](images/puck-sprite.png){:width="80px"}

You're still working on the **puck** sprite.

## Step 1

Add a `when I receive`{:class="block3events"} block and choose `reset`{:class="block3events"} from the drop-down menu.

Then add a `repeat until`{:class="block3control"} loop with a `mouse down?`{:class="block3sensing"} block.

```blocks3
when I receive [reset v]
repeat until <mouse down?>
end
```

## Step 2

Add a `go to`{:class="block3motion"} **stick** block and a `point towards`{:class="block3motion"} the mouse block inside the loop.

```blocks3
when I receive [reset v]
repeat until <mouse down?>
+ go to (stick v)
+ point towards (mouse-pointer v)
end
```

> [!TIP]
>
> Use the drop-down menu to select **stick**.
>
> ![The go to block drop-down menu with stick in the list.](images/goto-stick.png){:width="250px"}

## Now run your code

Click the **green flag** and check that the **puck** follows the **stick**.
You can move the **puck** to the blade (the end of the **stick**) in the next step.

![The puck follows the stick but sits in the wrong place.](images/step-3.gif){:width="450px"}
