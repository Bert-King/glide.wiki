[StateVerifier](https://github.com/Bert-King/glide/blob/master/library/src/main/java/com/bumptech/glide/util/pool/StateVerifier.java)

[模板模式(Template Pattern)讲解一](https://www.runoob.com/design-pattern/template-pattern.html)

[模板模式(Template Pattern)讲解二](http://c.biancheng.net/view/1376.html)

[模板模式(Template Pattern)讲解三](https://refactoringguru.cn/design-patterns/catalog)

```java
/**
 * 抽象(模板)类 StateVerifier 定义了两个抽象方法
 * 1. throwIfRecycled()
 * 2. setRecycled()
 */
public abstract class StateVerifier {
  // 省略无关代码...

  /**
   * Throws an exception if we believe our object is recycled and inactive (i.e. is currently in an
   * object pool).
   */
  public abstract void throwIfRecycled();

  /** Sets whether or not our object is recycled. */
  abstract void setRecycled(boolean isRecycled);

  // 具体的实现类：DefaultStateVerifier
  private static class DefaultStateVerifier extends StateVerifier {
    private volatile boolean isReleased;

    @Synthetic
    DefaultStateVerifier() {}

    @Override
    public void throwIfRecycled() {
      if (isReleased) {
        throw new IllegalStateException("Already released");
      }
    }

    @Override
    public void setRecycled(boolean isRecycled) {
      this.isReleased = isRecycled;
    }
  }

  // 具体的实现类：DebugStateVerifier
  private static class DebugStateVerifier extends StateVerifier {
    // Keeps track of the stack trace where our state was set to recycled.
    private volatile RuntimeException recycledAtStackTraceException;

    @Synthetic
    DebugStateVerifier() {}

    @Override
    public void throwIfRecycled() {
      if (recycledAtStackTraceException != null) {
        throw new IllegalStateException("Already released", recycledAtStackTraceException);
      }
    }

    @Override
    void setRecycled(boolean isRecycled) {
      if (isRecycled) {
        recycledAtStackTraceException = new RuntimeException("Released");
      } else {
        recycledAtStackTraceException = null;
      }
    }
  }
}

```
![StateVerifier的UML](https://github.com/Bert-King/glide/blob/master/WX20210728-173020.png)
