```
import io.moyada.medivh.annotation.NotBlank;

public class Person {

    @NotBlank
    private String name;
}
```

## After Complied

```
import io.moyada.medivh.support.Util;

public class Person {
    private String name;

    public Person() {
    }

    public String invalid0() {
        if (this.name == null) {
            return "name is null";
        } else {
            return Util.isBlank(this.name) ? "name is blank" : null;
        }
    }
}
```