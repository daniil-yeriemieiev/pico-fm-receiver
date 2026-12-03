Controls and operating modes
============================

The receiver is operated with one EC11 rotary encoder and its pushbutton
(``SW``). It has two operating modes: **Normal mode** and the
**Auto-Scan menu**. It starts in Normal mode at 88,3 MHz with volume 5.

Button gestures
---------------

Gestures are recognised by :class:`multi_button.MultiFunctionButton`.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Gesture
     - Detection
   * - Single click
     - One short press. Reported after the 400 ms double click window
       has passed.
   * - Double click
     - Two short presses with a gap shorter than 400 ms.
   * - Press and hold
     - Button held for at least 600 ms.

Normal mode
-----------

The encoder changes either the frequency or the volume. The active value
is underlined on the display.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Control
     - Action
   * - Rotate (frequency)
     - Tunes from 88,0 to 108,0 MHz in 100 kHz steps with wrap-around.
       The tuner is written 120 ms after the last step. Ignored while a
       seek is running.
   * - Rotate (volume)
     - Sets the volume from 0 to 15. Value 0 mutes the output.
   * - Single click
     - Switches the encoder between frequency and volume.
   * - Press and hold
     - Seeks upwards to the next strong station.
   * - Double click
     - Opens the Auto-Scan menu (stops a running seek).

Auto-Scan menu
--------------

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Control
     - Action
   * - Single click
     - Starts a scan of the whole band, or stops the running scan and
       returns to the previous frequency.
   * - Rotate
     - Scrolls through the found stations (only when no scan is running).
   * - Press and hold
     - Tunes to the highlighted station and returns to Normal mode in
       frequency control (only when no scan is running).
   * - Double click
     - Returns to Normal mode. A running scan is aborted and the previous
       frequency is restored.

The found stations are kept in the temporary file ``autoscan_tmp.csv``.
A new scan overwrites it, and it is deleted when the program exits.

Serial log
----------

Events are printed with a time stamp to the USB serial terminal. The tags
are ``INIT``, ``MODE``, ``TUNE``, ``VOL``, ``SEEK``, ``SCAN``, ``RDS``,
``STORE`` and ``EXIT``. ``boot.py`` prints a ``BOOT`` line at power-up.
