## Repeat clones

Create six ice clones in a line above the original ice cube.

![ice sprite](images/ice-sprite.png){:width="80px"}

You're still working on the **ice** sprite.

Put the `create clone`{:class="block3control"} and `change y`{:class="block3motion"} blocks inside a `repeat`{:class="block3control"} loop set to `6`{:class="block3control"}.

```blocks3
when green flag clicked
go to x: (139) y: (-120)
+repeat (6)
create clone of (myself v)
change y by (45)
end
```

> [!TIP]
>
> Experiment with the number in the `repeat`{:class="block3control"} loop to make a longer or shorter line of **ice**.

## Now run your code

Click the **green flag**. Check that a line of seven **ice** cubes appears.
That is six clones, plus the original **ice** cube.

![A column of ice cubes down the right of the stage, with the player and stick.](images/step-12.png){:width="450px"}
