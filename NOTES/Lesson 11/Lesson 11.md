# Css Grid
Css grid is better than nested layout.


# Below is a representation of inline styles eg. 
<!Doctype.html>
<html>
    <head>
        <title></title>
    </head>
    <body>
        <div style="background-color:blue;color:blue"></div>        
    </body>
</html>

# Grid is a layout with rows and columns.

# Always use css properties:
display:grid;

# To set how many columns our grid have we use css properties:
grid-templates-columns:100px 100px;
which means our grid has two columns , both 100px width.
If there are more columns than assigned in grid , the remaining grids will just wrap around next line.

# Special values in grid
1. Fr (free space)
 eg. grid-templates-columns:100px 1fr;
which means the grid will have 2 columns and the second column will have free space which means it will take the entire space.
2. syntax : grid-templates-columns: 100px 1fr 1fr;
If there are two columns with value "1fr" then they both will take equal amount of remaining space.
3. syntax : grid-templates-columns: 100px 1fr 2fr;
If there are columns with different fr value like here the second columnn with 2fr will take twice as space of remaining value as compared to first column with 1fr.
4. To create gaps between columns
column-gap:20px;
5. To create gaps between rows
row-gap:20px;