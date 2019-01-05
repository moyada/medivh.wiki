```
import io.moyada.medivh.annotation.*;

@Throw
public class Case4 {

    public boolean save(@NotBlank String name,
                        @NumberRule(min = "0") Double price,
                        @Return("false") Counter counter) {
        System.out.println(name);
        System.out.println(price);
        System.out.println(counter);
        return true;
    }

    @Return("null")
    public Counter get1(@NotNull String name) {
        return new Counter();
    }

    @Exclusive
    public Counter get2(@NotNull String name) {
        return new Counter();
    }
}
```

## After Compiled

```
import io.moyada.medivh.support.Util;

public class Case4 {
    public Case4() {
    }

    public boolean save(String name, Double price, Counter counter) {
        if (name == null) {
            throw new IllegalArgumentException("Invalid input parameter, cause name is null");
        } else if (Util.isBlank(name)) {
            throw new IllegalArgumentException("Invalid input parameter, cause name is blank");
        } else if (price == null) {
            throw new IllegalArgumentException("Invalid input parameter, cause price is null");
        } else if (price < 0.0D) {
            throw new IllegalArgumentException("Invalid input parameter, cause price less than 0.0");
        } else if (counter == null) {
            return false;
        } else {
            String mvar_0 = counter.invalid0();
            if (mvar_0 != null) {
                return false;
            } else {
                System.out.println(name);
                System.out.println(price);
                System.out.println(counter);
                return true;
            }
        }
    }

    public Counter get1(String name) {
        return name == null ? null : new Counter();
    }

    public Counter get2(String name) {
        if (name == null) {
            throw new IllegalArgumentException("Invalid input parameter, cause name is null");
        } else {
            return new Counter();
        }
    }
}
```