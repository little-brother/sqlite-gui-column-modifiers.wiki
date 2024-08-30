# What is a column modifier
Sometimes you may need to slightly transform values in a resultset before analyzing it. Some transformation easily can be implemented as a part of an query, but others aren't e.g. splitting each 3 digits in a number `1234567` to `1 234 567`. The solution is a column modifier. It don't change an original dataset and can be reverted at any time. Modifiers can change a text, text and background colors and even entire cell rendering. 

![column modifier](https://github.com/user-attachments/assets/b90330d8-b647-4124-a7dd-2ebfa402ea46)

# Alternative: using custom functions
Any custom function with a single argument may be used as a simple text modification e.g. `get first 3 chars and join it with last 3 chars` is equal to `select substr(?1, 1, 3) || substr(?1, -3)`. Moreover you can use them to show relative values e.g. to convert `id` to `name` by `select fullname from customers where id = ?1`. But the main disadvantage is poor performance: a function query have to be executed for each value, so if you have 1000 rows in a dataset then the such modifier will perform 1000 queries.
 
# How to create own plugin
The repository contains several plugins. Most of them are simplified to be a good start point. There are 5 functions that may be implemented depends your needs:
1. **`BOOL __stdcall setText(HWND hListWnd, int colNo, const unsigned char* data, int dataLen, int dataType, TCHAR* output16)`**<br>
    You should implement this function if you want to change a cell text. 
    * `hListWnd` is an window handle with a dataset
    * `colNo` is a current modifier column (nodifier can be applyed to several columns)
    * `data` contains a `TCHAR`/`wchar_t` string if `dataType` is not `SQLITE_BLOB`.
    * `dataLen` provides a size of BLOB or a string length. 
    * `dataType` is one of `SQLITE_TEXT`, `SQLITE_INTEGER`, `SQLITE_FLOAT`, `SQLITE_BLOB` and `SQLITE_NULL`. The plugin has to define these constants itself.
    * `output16` is an output buffer. Max. length is `1024`.

    The return value have to be `TRUE` if you want to change a default text.

   Example: [lowercase](https://github.com/little-brother/sqlite-gui-column-modifiers/blob/main/lowercase/src/main.c)-plugin. 
2. **`BOOL __stdcall setColor(NMLVCUSTOMDRAW* pCustomDraw, const unsigned char* data, int dataLen, int dataType)`**<br>
   This function should be defined to change cell colors. <br>
    * `pCustomDraw` is a pointer to a [paint structure](https://learn.microsoft.com/en-us/windows/win32/api/commctrl/ns-commctrl-nmlvcustomdraw). You should include `commctrl.h` to define it.
    * Last 3 arguments are same to `setText`-arguments.

    The return value is not used currently. Should be `TRUE`.

    Example: [heatmap](https://github.com/little-brother/sqlite-gui-column-modifiers/blob/main/heatmap/src/main.c)-plugin.
3. **`BOOL __stdcall render(NMLVCUSTOMDRAW* pCustomDraw, const unsigned char* data, int dataLen, int dataType)`**<br>
    This function should be implemented to change cell render. <br>
    * `pCustomDraw` is a pointer to a [paint structure](https://learn.microsoft.com/en-us/windows/win32/api/commctrl/ns-commctrl-nmlvcustomdraw). You should include `commctrl.h` to define it.
    * Last 3 arguments are same to `setText`-arguments.

    The return value should be `TRUE` to ignore default render.

    Example: [0__100](https://github.com/little-brother/sqlite-gui-column-modifiers/blob/main/0__100/src/main.c)-plugin.
4. **`BOOL __stdcall activate(HWND hListWnd, int colNo, TCHAR* err16)`**<br>
    Implement it if you need to make some initilization work. On an error the function should return `FALSE` and put a cause to `err16`-buffer (max. length is `255`). If your plugin has runtime settings this function is a right place to show a parameter dialog.

    Example: [heatmap](https://github.com/little-brother/sqlite-gui-column-modifiers/blob/main/heatmap/src/main.c)-plugin (to calculate min and max value in a column and to store these values as a property).
5. **`BOOL __stdcall deactivate(HWND hListWnd, int colNo)`**<br>
    This function is to free resources. The return value is ignored. Should be `TRUE`.

    Example: [heatmap](https://github.com/little-brother/sqlite-gui-column-modifiers/blob/main/heatmap/src/main.c)-plugin.