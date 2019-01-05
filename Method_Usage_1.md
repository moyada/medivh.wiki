```
import io.moyada.medivh.annotation.NotNull;
import io.moyada.medivh.annotation.NumberRule;
import io.moyada.medivh.annotation.Throw;

public class Case1 {

    public void save(@Throw @NotNull String name,
                     @Throw(NumberFormatException.class) @NumberRule(min = "0") Double price,
                     @Throw Counter counter) {
        System.out.println(name);
        System.out.println(price);
        System.out.println(counter);
    }
}
```

## After Compiled

```
public class Case1 {
    public Case1() {
    }

    public void save(String name, double price, Counter counter) {
        if (name == null) {
            throw new IllegalArgumentException("Invalid input parameter, cause name is null");
        } else if (price < 0.0D) {
            throw new NumberFormatException("Invalid input parameter, cause price less than 0.0");
        } else if (counter == null) {
            throw new IllegalArgumentException("Invalid input parameter, cause counter is null");
        } else {
            String mvar_0 = counter.invalid0();
            if (mvar_0 != null) {
                throw new IllegalArgumentException("Invalid input parameter, cause " + mvar_0);
            } else {
                System.out.println(name);
                System.out.println(price);
                System.out.println(counter);
            }
        }
    }
}
```