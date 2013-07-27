# Things that must be kept from plotinum


# Issues/Difficulties with current design
Brendan Tracey: In the current design, I do not like that the font sizings, line styles, etc. are in absolute units and not in units relative to the plot. For example, if you take the example plots in the current plotinum package, but save them as 8" x 8", the axis labels get much smaller. See the 5th post of https://groups.google.com/forum/#!topic/plotinum-discuss/9lyDiFXQNuw for the steps it currently takes to scale the axes as the plot scales.  
David Samborski: When using gui (X Windows or other) having dynamic plotters is a good idea in order to update data as you go. Also, being able to remove plotters from the plot object would be good, or just clearing all plotters off the plot so you don't have to recreate your plot each time you paint to the window.

# Approaches to dealing with issues
David Samborski: Creating a vg.Canvas type is a good method to add gui implementation. I added a Paint() method, but I'm not sure that's the best method. At the very least the ximg.Draw() method should be called in other places, but I'm not sure where.

# Wishes for future design
Brendan Tracey: I would like to see heat maps and possibly contour maps. 

Brendan Tracey: It would be nice to see some "convenience functions" like SimplePlot(x,y []float64, name string, withLine bool), which creates a scatter plot with or without the points connected. If you don't need the power of Plotinum, it's a lot of lines of code to just quickly plot something.  