# Space Engineers FAQ

## Why Can't My Ship Lift Off the Ground?

Assuming it has enough power and thrust to actually lift off, if it's a small grid ship, the server might think part of it is in the voxels, and it needs to be dug out. If it's large grid, the same thing applies, but the server might also think the grid is a station, which would require converting to ship in the Info tab.

## Why Did My Ship Disappear?

Grid cleanup is run every hour. Use `!cleanup` in-game to see what all gets cleaned up. The main thing is removing grids with the default name ("Small Grid XXXX" and "Large Grid XXXX") if no players are nearby, so be sure to rename your grids if you want to keep them.

## Are In-Game Scripts Enabled?

Yes, the Programmable Block and in-game scripts are enabled. The only restriction with their use is to not use scripts with the express purpose of degrading server performance.
