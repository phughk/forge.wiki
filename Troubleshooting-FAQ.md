This is a list of basic questions that come up for most new players, before running to the discord about your issue, please review this FAQ for some of the more common issues.

### My screen is zoomed in I can't read anything, how can I fix this?

The newer versions of java "support" OS hi-dpi scaling suggestions, typically this is seen if you run on a 4K screen, and this scaling probably not set right for your display and comfort levels. You have three options;

- **Correct the scaling in your OS's settings**; set it to a more suitable scale, 125% or 150% for 4k displays (is about normal), windows may default to 200%.
- **Disable scaling using compatibility mode**; right click on the executable and open the properties, go to compatibility mode, and disable hi-dpi support.
- **Disable scaling using java command line argument**; in the .bat, .sh, or .command file you run (depending on your system), you can modify the line that starts with `java` and add `-Dsun.java2d.ddscale=false` to disable scaling at the java interpreter level.


### Another question...

reasoning

- **answer**; instructions
  - instruction details 
  - instruction details
- **answer 2**; instructions
  - etc.