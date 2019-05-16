# Get Ready for Android Q status bar and navigation bar

### Add inside your activity to draw behind the system navigation and status
```kotlin
window.decorView.systemUiVisibility = View.SYSTEM_UI_FLAG_LAYOUT_HIDE_NAVIGATION
```

### Add inside your style
```xml
<item name="android:navigationBarColor">@android:color/transparent</item>
<item name="android:statusBarColor">@android:color/transparent</item>
```

### If you need to make it semi transparent use this
```xml
<color name="black_transparent">#99000000</color>
```

### Change color of Status bar icons, add in your styles
```xml
<item name="android:windowLightStatusBar">true</item>
```

### Apply windows insets for status bar if needed
```kotlin
fun View.applyWindowsInsets() {
    ViewCompat.setOnApplyWindowInsetsListener(this) { v, insets ->
        val params = v.layoutParams as ViewGroup.MarginLayoutParams
        params.topMargin = insets.systemWindowInsetTop
        insets.consumeSystemWindowInsets()
    }
}
```

