Process description
===================

This page describes what the program does from power-up to shutdown.

Start-up
--------

#. :src:`boot.py <src/boot.py>` holds the Si4703 reset pin ``GP16`` low, so the tuner is
   silent, and runs the garbage collector.
#. :src:`main.py <src/main.py>` deletes a session file left over from an earlier run.
#. :meth:`fm_tuner.FmTuner.start` resets the tuner into I2C mode, starts
   the crystal oscillator and configures the chip (about 0,6 s). It
   raises ``OSError`` if the chip is not found.
#. The tuner is set to 88,3 MHz and volume 5.
#. The OLED, the encoder (with its interrupt) and the button are
   initialised.

Main loop
---------

The loop repeats with a 5 ms pause and performs these steps:

.. code-block:: text

   +-> 1. read the button gesture
   |   2. process encoder rotation (flag set by the interrupt)
   |   3. tune, if the encoder has been still for 120 ms
   |   4. every 30 ms: RDS polling, seek or auto-scan step
   |   5. redraw the OLED, if due
   +-- 6. sleep 5 ms

Manual tuning
-------------

Each encoder step only stores the requested frequency and shows it on the
display. When no new step arrives for 120 ms,
:meth:`fm_tuner.FmTuner.tune` writes the channel to the tuner. Tuning
clears the old RDS data.

Seek
----

#. Press and hold calls :meth:`fm_tuner.FmTuner.seek_start`.
#. :meth:`fm_tuner.FmTuner.seek_update` is called every 30 ms until it
   reports that the seek has finished. The loop keeps running meanwhile.
#. The display shows ``SEEKING..`` and ``- - -``.
#. If a station is found, the new frequency is shown. A result below
   88,0 MHz is replaced by 88,0 MHz.

Auto-Scan
---------

The scan is a state machine with three states.

.. list-table::
   :header-rows: 1
   :widths: 18 82

   * - State
     - Behaviour
   * - ``IDLE``
     - No scan. A single click saves the current frequency, clears the
       list, tunes to 88,0 MHz, starts a seek and goes to ``SEEKING``.
   * - ``SEEKING``
     - Waits for the seek to finish. A new station leads to ``WAIT_RDS``.
       A failed seek, a repeated frequency or a result below 88,0 MHz
       ends the scan: the previous frequency is restored and the state
       returns to ``IDLE``.
   * - ``WAIT_RDS``
     - Waits for the station name, at most 4700 ms. Stores RSSI,
       frequency and name (``---`` if none), starts the next seek and
       returns to ``SEEKING``.

RDS reception
-------------

Outside a seek, :meth:`fm_tuner.FmTuner.poll` reads the signal strength
and at most one RDS group every 30 ms. The station name and the RadioText
appear on the display once they are complete, see :doc:`software`.

Shutdown
--------

After ``Ctrl+C`` the program removes the encoder interrupt, switches off
the OLED and the tuner, and deletes the session file.
