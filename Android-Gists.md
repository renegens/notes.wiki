# Get Ready for Android Q status bar and navigation bar

### Add inside your activity to draw behind the system navigation and status
`window.decorView.systemUiVisibility = View.SYSTEM_UI_FLAG_LAYOUT_HIDE_NAVIGATION`

### Add inside your style
`<item name="android:navigationBarColor">@android:color/transparent</item>` 

`<item name="android:statusBarColor">@android:color/transparent</item>`

### If you need to make it semi transparent use this
`<color name="black_transparent">#99000000</color>`

