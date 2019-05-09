### Null Safety Explained
[https://www.raywenderlich.com/436090-null-safety-tutorial-in-kotlin-best-practices](https://www.raywenderlich.com/436090-null-safety-tutorial-in-kotlin-best-practices)

### Run for object execution
`onStackChangeListener?.run {
  invoke(files)
  println("pushing, calling " + toString())
}
`