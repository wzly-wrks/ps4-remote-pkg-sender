# Minimize to System Tray Feature

This pull request adds enhanced system tray functionality to the PS4 Remote PKG Sender application.

## Changes

1. **Enhanced Main Window Close Behavior**
   - When the main window is closed, it now shows a notification informing the user that the application is still running in the system tray
   - This provides better user experience by making it clear that the application hasn't been terminated

2. **Improved System Tray Functionality**
   - Added a tooltip to the system tray icon showing "PS4 Remote PKG Sender"
   - Added a click handler to the tray icon that toggles the main window visibility
   - This allows users to quickly show/hide the main window by clicking on the tray icon

## Benefits

- Better user experience by providing clear feedback when minimizing to tray
- More intuitive interaction with the application via the system tray
- Follows standard desktop application patterns for system tray behavior

## Implementation Details

- Modified `index.js` to show a notification when the main window is closed
- Enhanced `tray.js` to add tooltip and click handler for the tray icon
- No changes to the existing functionality, only enhancements to the user experience

## Testing

The changes have been tested on the development environment and work as expected:
- Closing the main window hides it and shows a notification
- Clicking the tray icon toggles the main window visibility
- All existing functionality continues to work as before