Software
========

User controls are described in :doc:`controls`, the screens in
:doc:`display` and the program flow in :doc:`process`.

Modules
-------

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - File
     - Purpose
   * - :src:`src/boot.py`
     - Holds the Si4703 in reset at power-up, enables garbage collection.
   * - :src:`src/main.py`
     - Configuration constants, serial logging, and multi-rate superloop.
   * - :src:`src/multi_button.py`
     - Gesture recognition (:class:`multi_button.MultiFunctionButton`):
       single click, double click, and hold.
   * - :src:`src/radio_ui.py`
     - OLED renderer (:class:`radio_ui.RadioUI`): 3x3 normal view and
       scrollable Auto-Scan table.
   * - :src:`src/station_store.py`
     - Session-only CSV cache (:class:`station_store.StationStore`) for
       auto-scan results.
   * - :src:`lib/fm_tuner.py`
     - Si4703 driver :class:`fm_tuner.FmTuner`: tune, seek, RSSI,
       RDS station name and RadioText.
   * - :src:`lib/rotary.py`, :src:`lib/rotary_irq_rp2.py`
     - Rotary encoder driver (Mike Teachman, MIT).
   * - :src:`lib/sh1106.py`, :src:`lib/gpio_devices.py`
     - OLED and button classes from the course (T. Fryza, MIT).

Timing plan
-----------

The program uses a multi-rate non-blocking superloop
(``LOOP_DELAY_MS`` = 5 ms) with a hardware interrupt for the encoder.
``asyncio`` is not used.

.. list-table::
   :header-rows: 1
   :widths: 20 18 20 42

   * - Activity
     - Mechanism
     - Interval
     - Task
   * - Encoder rotation
     - IRQ
     - on event
     - Sets ``encoder_rotated``; no I2C call in the handler.
   * - Button
     - polling
     - 5 ms
     - Debounce 15 ms, double click window 400 ms, hold after 600 ms.
   * - Deferred tune
     - settle timer
     - 120 ms
     - Calls ``radio.tune()`` once rapid rotation stops.
   * - Tuner and RDS
     - polling
     - 30 ms
     - ``radio.poll()`` / ``radio.seek_update()``; up to 4700 ms per
       station for RDS PS during auto-scan.
   * - OLED
     - throttled poll
     - 100 ms (50 ms min)
     - Redraws the framebuffer; the RadioText marquee moves every 250 ms.

RDS decoding
------------

:meth:`fm_tuner.FmTuner.poll` reads one RDS group per call. The decoder
uses the block error counters of the Si4703 and keeps:

* ``ps``: station name (8 characters), from groups 0A/0B; accepted after
  two identical complete readings.
* ``rt``: RadioText (up to 64 characters), from groups 2A/2B; published
  only when every character up to the end marker was received. A change
  of the A/B flag clears the text.
* ``pi``: programme identification code.