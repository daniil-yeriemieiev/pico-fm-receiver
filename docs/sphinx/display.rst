OLED display
============

The 128x64 SH1106 OLED is connected to I2C0 (``GP4`` / ``GP5``, 400 kHz).
The screens are drawn by :class:`radio_ui.RadioUI`
(source: :src:`src/radio_ui.py`) with the 8x8 pixel font. The display is redrawn every 100 ms, or after 50 ms when the state
has changed.

Normal mode
-----------

The screen is divided into 3 rows and 3 columns (row.column).

.. code-block:: text

    x:  0          44                          127
   y=0  +---------+-------------------------------+
        | 1.1     | 1.2 - 1.3                     |  Row 1 (y 0-19)
        | [|||]34 | KISS     (RDS PS / SEEKING..) |
   y=20 +---------+-------------------------------+
        | 2.1     | 2.2 - 2.3                     |  Row 2 (y 21-41)
        |  88.3   | Now playing... (RT marquee)   |
        |  -----  |                               |
   y=42 +---------+-------------------------------+
        | 3.1     | 3.2 - 3.3                     |  Row 3 (y 43-63)
        |  <)))   | [########----]  10            |
   y=63 +---------+-------------------------------+

.. list-table::
   :header-rows: 1
   :widths: 12 20 68

   * - Zone
     - Content
     - Position (pixels) and notes
   * - 1.1
     - Signal strength
     - Dynamic 0 to 4 bar icon at x = 2, y = 4; RSSI at x = 18, y = 6.
   * - 1.2 to 1.3
     - Station name
     - x = 44, y = 6. RDS PS (up to 8 characters), ``SEEKING..`` or
       ``NO RDS``.
   * - 2.1
     - Frequency
     - x = 0, y = 28, in MHz; underlined (y = 37) in frequency mode.
   * - 2.2 to 2.3
     - RadioText
     - x = 44, y = 28, 10 characters, scrolling (250 ms step). Shows
       ``- - -`` while seeking or until a complete text is received, also
       when the station sends no RadioText.
   * - 3.1
     - Speaker icon
     - Dynamic icon at x = 2, y = 48: crossed out at volume 0, 1 to 3
       waves scaling with volume.
   * - 3.2 to 3.3
     - Volume
     - Bar at x = 44, y = 50 (56x8 pixels), value at x = 106, y = 50;
       underlined (y = 59) in volume mode.

Auto-Scan menu
--------------

The full screen shows a table with up to 5 visible rows. The highlighted
row is drawn with inverted colours.

.. code-block:: text

    x:  0    19        63                      127
   y=0  +-----------------------------------------+
        | RS  FREQ     RDS                   2/12 |  Header (or "SCAN  95.1 [4]")
   y=10 +-----------------------------------------+
        | 34  87.6     IMPULS                     |
        |[41  88.3     KISS    ]                  |  Inverted highlight bar
        | 28  95.1     R-ZURNAL                   |  (up to 5 visible rows)
        | 22  99.4     ---                        |
        | 37 105.5     EVROPA 2                   |
   y=63 +-----------------------------------------+

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - State
     - Content
   * - Header, scan stopped
     - Column names ``RS``, ``FREQ``, ``RDS`` and the position of the
       selected station.
   * - Header, scan running
     - ``SCAN``, the current frequency and the number of found stations.
   * - Empty list, scan stopped
     - ``No stations``, ``Click: Scan``, ``2xClick: Back``.
   * - Empty list, scan running
     - ``Searching...``
   * - Station without RDS name
     - ``---`` in the ``RDS`` column.
