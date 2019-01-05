```
import io.moyada.medivh.annotation.Return;
import io.moyada.medivh.annotation.Throw;

public class Case2 {

    @Return("false")
    public boolean save(@NotNull String name,
                        @NumberRule(min = "0") Double price,
                        @Throw Counter counter) {
        System.out.println(name);
        System.out.println(price);
        System.out.println(counter);
        return true;
    }
}
```

## After Compiled

```
public class Case2 {
    public Case2() {
    }

    public boolean save(String name, Double price, Counter counter) {
        if (name == null) {
            return false;
        } else if (price == null) {
            return false;
        } else if (price < 0.0D) {
            return false;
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
                return true;
            }
        }
    }
}
```