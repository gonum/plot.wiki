# Things that must be kept from plotinum


# Issues/Difficulties with current design
Brendan Tracey: In the current design, I do not like that the font sizings, line styles, etc. are in absolute units and not in units relative to the plot. For example, if you take the example plots in the current plotinum package, but save them as 8" x 8", the axis labels get much smaller. See the 5th post of https://groups.google.com/forum/#!topic/plotinum-discuss/9lyDiFXQNuw for the steps it currently takes to scale the axes as the plot scales.  

# Approaches to dealing with issues


# Wishes for future design
Brendan Tracey: I would like to see heat maps and possibly contour maps. 

Brendan Tracey: It would be nice to see some "convenience functions" like SimplePlot(x,y []float64, name string, withLine bool), which creates a scatter plot with or without the points connected. If you don't need the power of Plotinum, it's a lot of lines of code to just quickly plot something.  