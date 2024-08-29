# What is a column modifier
Sometimes you may need to slightly transform values in a resultset before analyzing it. Some transformation easily can be implemented as a part of an query, but others aren't e.g. splitting each 3 digits in a number `1234567` to `1 234 567`. The solution is a column modifier. It don't change an original dataset and can be reverted at any time. Modifiers can change a text, text and background colors and even entire cell rendering. 

![column modifier](https://github.com/user-attachments/assets/b90330d8-b647-4124-a7dd-2ebfa402ea46)

# Alternative: using custom functions
Any custom function with a single argument may be used as a simple text modification e.g. `get first 3 chars and join it with last 3 chars` is equal to `select substr(?1, 1, 3) || substr(?1, -3)`. Moreover you can use them to show relative values e.g. to convert `id` to `name` by `select fullname from customers where id = ?1`. But the main disadvantage is poor performance: a function query have to be executed for each value, so if you have 1000 rows in a dataset then the such modifier will perform 1000 queries.
 
# How to create own plugin
The repository contains several plugins. Most of them are simplified to be a good start point. There are 5 functions that may be implemented depends your needs:
1. `BOOL __stdcall setText(HWND hListWnd, int colNo, const unsigned char* data, int dataLen, int dataType, TCHAR* output16)`
2. `BOOL __stdcall setColor(NMLVCUSTOMDRAW* pCustomDraw, const unsigned char* data, int dataLen, int dataType)`
3. `BOOL __stdcall render(NMLVCUSTOMDRAW* pCustomDraw, const unsigned char* data, int dataLen, int dataType)`
4. `BOOL __stdcall activate(HWND hListWnd, int colNo, TCHAR* err16)`
5. `BOOL __stdcall deactivate(HWND hListWnd, int colNo)`
