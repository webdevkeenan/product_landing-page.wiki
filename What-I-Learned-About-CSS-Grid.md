# Objective 

Writing down what I learned about CSS Grid to reinforce it. I also plan to record how I utilize it in my product landing page.

# CSS GRID BASICS

## Enabling Grid

Like flexbox; you use the display property and add a value of "grid" to turn the elements inside of a container to turn the items within it into "grid" items. It appears that the grid items stretch to fill the entire space of the grid container unless otherwise specified. The "Justify-content" and "align-items" properties that are used in flexbox still appear to work with CSS Grid.

```
HTML 
__________
<body>
    <div class="container">
        <div class="box" style="background-color: blue;"></div>
        <div class="box" style="background-color: green;"></div>
        <div class="box" style="background-color: red;"></div>
    </div>
</body>

___________

CSS

___________

.Container {
   display: grid;
}
```

![Screenshot from 2023-08-12 17-45-21](https://github.com/webdevkeenan/product_landing-page/assets/42125735/99bbcccf-0008-4a4b-9d3f-2c5dded9d19b)


## Visualize CSS Grid with DevTools

CSS Grid can be viewed with the browser's development tools. (Right Click + Inspect) Within the "layout" section of the dev tools make sure that the grid container as well as the line, area numnber, and area names are checked.
It's possible to set custom names for the lines but I have not found a use for this yet. This may be useful for more complex layouts but for now it seems to make my projects take longer to complete. 

![Screenshot from 2023-08-12 15-15-25](https://github.com/webdevkeenan/product_landing-page/assets/42125735/31854b3e-862c-4613-b26e-a48e502a610e)

## Define CSS Grid Columns with grid-template-columns

Using CSS Grid has been somewhat difficult to grasp at first. But I am having fun with it. It appears to be more precise than Flexbox.
You can specify the exact amount of space you want your objects to take and the exact placement within the grid. With Flexbox you are limited to one dimension of movement across the X and Y axis. The items size can be set precisely with pixels. But it is best to use the "fr" (fraction) value. In most cases it is best to use relative units.

```
.container {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr 1fr: 
  grid-template-rows: 1fr 1fr 1fr 1fr
}
```

Using Grid template allows the user to create a "grid" (if you will). This grid will still be there even if the user does not have any grid items within the grid container. I provided an example below:

![Screenshot from 2023-08-12 19-06-32](https://github.com/webdevkeenan/product_landing-page/assets/42125735/20f5c647-d3b6-4e11-81f6-b217dea66ba1)



![Screenshot from 2023-08-12 16-37-05](https://github.com/webdevkeenan/product_landing-page/assets/42125735/8791f488-29cc-47aa-baf0-29bfbe5e0e20)


## Converting a Single-Column Layout

## Adjust Row Heights in an Existing Layout

## Combining Rows and Columns to Create Layouts

## Paragraph Layout with CSS Grid