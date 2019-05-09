### Animate image in a carousel

`val animation = AnimationDrawable().apply {
            addFrame(ContextCompat.getDrawable(this@LoginActivity, R.drawable.background_login_pic_one)!!, 5000)
            addFrame(ContextCompat.getDrawable(this@LoginActivity, R.drawable.background_login_pic_two)!!, 5000)
            addFrame(ContextCompat.getDrawable(this@LoginActivity, R.drawable.background_login_pic_three)!!, 5000)
            isOneShot = false
            setEnterFadeDuration(400)
            setExitFadeDuration(400)
        }
        image.backgroundDrawable = animation
        animation.start()
`
