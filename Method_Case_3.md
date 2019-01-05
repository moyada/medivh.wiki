```
import io.moyada.medivh.annotation.Exclusive;
import io.moyada.medivh.annotation.Return;

public class Case3 {

    @Return("null")
    public Counter get(@Return @NotNull String name,
                       @NumberRule(min = "0") Double price,
                       Long uuid,
                       @Exclusive Boolean log) {
        return new Counter();
    }
}
```

## After Compiled

```
public class Case3 {
    public Case3() {
    }

    public Counter get(String name, Double price, Long uuid, Boolean log) {
        if (name == null) {
            return new Counter();
        } else if (price == null) {
            return null;
        } else if (price < 0.0D) {
            return null;
        } else {
            return uuid == null ? null : new Counter();
        }
    }
}
```