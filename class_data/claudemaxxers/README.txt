Recordings: phyphox "Acceleration (with g)", phone in the front trouser pocket, CSV (comma, decimal point).
Layout: <person>/<activity>/<recording>.zip  (person codes p01..p03, no names)

Notes for other teams:
- p03/walking/yurume_1.zip, p03/walking/yurume-2.zip: exported as Excel by mistake; converted to the
  phyphox CSV zip layout (Raw Data.csv + meta/device.csv + meta/time.csv), values unchanged.
- p02/sitting, p02/standing: the phone was in the pocket upside down with the screen facing out
  (rotated 180 deg about the phone's x axis; standing mean y was -9.7 m/s^2). We rotated it back to the
  protocol orientation by flipping the sign of the y and z columns (x and absolute acceleration unchanged).
- Several stair recordings were paused and restarted (see meta/time.csv START/PAUSE events);
  the phone was handled at every pause, so trim around each pause, not only at the start and end.
