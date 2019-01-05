```
import io.moyada.medivh.annotation.NotBlank;

public class Person {

    @NotBlank
    public abstract String getName();
}
```

## After Complied

```
import io.moyada.medivh.support.Util;

public abstract class Person {
    public Person() {
    }

    public abstract String getName();

    public String invalid0() {
        if (this.getName() == null) {
            return "getName() is null";
        } else {
            return Util.isBlank(this.getName()) ? "getName() is blank" : null;
        }
    }
}
```