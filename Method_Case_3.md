```
import io.moyada.medivh.annotation.Return;

public class Case3 {

    @Return("null")
    public Counter get(@Return @NotNull String name,
                       @NumberRule(min = "0") Double price) {
        return new Counter();
    }
}

```

## After Compiled

```
public class Case3 {
    public Case3() {
    }

    public Counter get(String name, Double price) {
        if (name == null) {
            return new Counter();
        } else if (price == null) {
            return null;
        } else {
            return price < 0.0D ? null : new Counter();
        }
    }
}

```