gpui_platform_windows: Clear all window callbacks when `WindowsWindow` drops and
prevent in-flight callbacks from restoring themselves after close, stopping
paired `window not found` errors when `WM_MOUSELEAVE` or other messages reach an
HWND awaiting destruction.
