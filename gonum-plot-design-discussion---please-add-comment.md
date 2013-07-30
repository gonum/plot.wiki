# Things that must be kept from plotinum


# Issues/Difficulties with current design
David Samborski: When using gui (X Windows or other) having dynamic plotters is a good idea in order to update data as you go. Also, being able to remove plotters from the plot object would be good, or just clearing all plotters off the plot so you don't have to recreate your plot each time you paint to the window.

# Approaches to dealing with issues
David Samborski: Creating a vg.Canvas type is a good method to add gui implementation. I added a Paint() method, but I'm not sure that's the best method. At the very least the ximg.Draw() method should be called in other places, but I'm not sure where.
