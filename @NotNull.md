```
import io.moyada.medivh.annotation.NotNull;
import io.moyada.medivh.annotation.Variable;

@Variable("check0")
public class Param {

    @NotNull
    private String name;

    @NotNull
    private Object value;
}
```

## After Compiled

```
public class Param {
    private String name;
    private Object value;

    public Param() {
    }

    public String check0() {
        if (this.name == null) {
            return "name is null";
        } else {
            return this.value == null ? "value is null" : null;
        }
    }
}
```