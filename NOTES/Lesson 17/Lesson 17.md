# OTHER USEFUL CSS PROPERTIES
1. @media (max-width:600px){
    .video-grid{
        grid-templates-column: 1fr 1fr;
    }
}

This is called media query . This decides what will be the layout of the page if the width is till 600px. 
other eg.
@media (min-width:200px) and (max-width:500px){
    .video-grid{
        grid-templates-column: 1fr 1fr 1fr 1fr;
    }
}

2. Css shorthand properties: 
Instead of writting all padding-left , padding-right etc etc.
Directly write : padding: 1px 1px 1px px;
It targets as top left bottom right; same goes for margin.

Also shortcut for border: 1px solid gray;
first value: width,second value:style , third value: color.

3. Inheritance :
Some properties assigned to outer elements gets inherited by inner elements , Mostly text porperties are inherited.

4. Semantic elements:
Header ,nav etc are also elements similar to div . They have different meanings to search egines .

5. Comments:
 Comments in html:
 <!-- Comment here  -->

 Comments in css:
 /* Comment here */