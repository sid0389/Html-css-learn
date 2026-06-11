# FLEX BOX
 Flexbox also requires a container to work similar to div
 eg.
 <div>   <- this div is the container
    <div>d1</div>
    <div>d2</div>
 </div>
 
 To turn a container into a flexbox it needs two properties.
 1. display:flex;
 2. flex-direction:row; (this will align the elements horizontally)
 Inside flexbox , divs act like inline block element(they'll take as much space as they need to while maintaining the alignment).
 If we exand the second div taller the first div will also be aligned.

 flex:1 -> It is equivalent to 1fr in grid.
 flex:2 -> It is equivalent to 2fr in grid.

 # Diffenrence in flex and grid.
 Grid is more rigid.
 flexbox contains flexible width. 
 In flexbox, when we move the elements they keep their width which causes flexible layout, unlike grid.

 Flexbox are used in nav bar cuz nav bar keeps on changing.

 # Flexbox properties:
 1.justify-content:
                        IT TELLS HOW SHOULD THE LEFTOVER HORIZONTAL SPACE(HORIZONTAL SPACE BECAUSE WE WROTE flex-direction:row) SHOULD BE DISTRIBUTED. IT DISTRIBUTES FREE SPACE. 
    It has three 4 properties:
    default value is "start"
    i. justify-content:center   ___[A][B][C]___
    ii.justify-content:end     _____[A][B][C]
    iii.justify-content:space-between [A]___[B]___[C] (edges touches sides)
    iv.justify-content:space-evenly  __ [A] __ [B] __ [C] __

2.align-items:
                  It tells how it aligns inside the border.
It has following properties:
i.align-items:center.   It will be placed vertically centered.

ii.aign-items:start.     This means they will not be stretched till the border line below.

iii.align-items:end      This means they will be at opposite the position of start. 


new css property:
# max-width:100px; this means when you apply max width with flex width , the maximum width the container can have is 100.