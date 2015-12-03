Welcome to the nebulair.github.io wiki!

# Wiki on how to edit the website

Website is written in [less](http://lesscss.org/)

Follow the instructions on how to install less

to make styling (css) edits open the less files in your favourite editor. To visualize the code well you may have to install a less package for your editor.

Less works with classes and is a lot easier to change a lot of stuff at the same time. for example in Variables.less you can change the brand colour. It will then change the primary colour everywhere to that colour.


To see the less in effect you have to compile it. On mac it goes like this:
*   CD into the directory with the Less
*   type this command into the terminal: `lessc creative.less creative.css`
*  this will compile the less into a file called creative.css
*   you can then drag the file from the less folder to the css folder and replace the file that is there

your website will then render the CSS and show you the changed brand colour.

Peace! 