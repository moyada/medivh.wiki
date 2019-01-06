```
import io.moyada.medivh.annotation.NotBlank;

public class Person {

    @NotBlank
    public abstract String getName();
}
```

## After Complied

```
public abstract class Person {
    public Person() {
    }

    public abstract String getName();

    public static boolean isBlank(String str) {
        int length = str.length();
        if (length == 0) {
            return true;
        } else {
            for(int i = 0; i < length; ++i) {
                char ch = str.charAt(i);
                if (ch != ' ') {
                    return false;
                }
            }

            return true;
        }
    }

    public String invalid0() {
        if (this.getName() == null) {
            return "getName() is null";
        } else {
            return isBlank(this.getName()) ? "getName() is blank" : null;
        }
    }
}
```