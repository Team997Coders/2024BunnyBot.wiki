# Tote Mover
* 4 statea (enum?): STOWED, HOLD, PREP, CAPTURE
   * each state has the arms extended further out.
   * should we have a fast retract move to protect the arms?
   * Start match fully retracted in STOW mode.

* Sensors:
   * Limit switch to identify when mechanism is fully retracted.  Will reset the motor encoder.
   * Motor encoder (NEO) is the primary measurement sensor for tote mover position
   * Vision system mounted to get a clear view of April tag on the tote
   * Simple distance sensor to identify/validate tote capture.