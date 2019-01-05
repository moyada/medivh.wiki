```
import io.moyada.medivh.annotation.Throw;

public class CaseThrow {

    public boolean save(@Throw @NotNull String name,
                        @Throw(NumberFormatException.class) @NumberRule(min = "0.0") double price,
                        boolean putaway) {
        System.out.println(name);
        System.out.println(price);
        System.out.println(putaway);
        return true;
    }

    @Throw
    public void update(Product product,
                       @Nullable Counter counter) {
        System.out.println(product);
        System.out.println(counter);
    }

    public void update(@Throw Product product,
                       @Throw(message = "price error") @NumberRule(min = "0.0") Double price) {
        System.out.println(product);
        System.out.println(price);
    }
}
```

## After Compiled

```
public class CaseThrow {
    public CaseThrow() {
    }

    public boolean save(String name, double price, boolean putaway) {
        if (name == null) {
            throw new IllegalArgumentException("Invalid input parameter, cause name is null");
        } else if (price < 0.0D) {
            throw new NumberFormatException("Invalid input parameter, cause price less than 0.0");
        } else {
            System.out.println(name);
            System.out.println(price);
            System.out.println(putaway);
            return true;
        }
    }

    public void update(Product product, Counter counter) {
        if (product == null) {
            throw new IllegalArgumentException("Invalid input parameter, cause product is null");
        } else {
            String mvar_0 = product.invalid0();
            if (mvar_0 != null) {
                throw new IllegalArgumentException("Invalid input parameter, cause " + mvar_0);
            } else {
                if (counter != null) {
                    mvar_0 = counter.invalid0();
                    if (mvar_0 != null) {
                        throw new IllegalArgumentException("Invalid input parameter, cause " + mvar_0);
                    }
                }

                System.out.println(product);
                System.out.println(counter);
            }
        }
    }

    public void update(Product product, Double price) {
        if (product == null) {
            throw new IllegalArgumentException("Invalid input parameter, cause product is null");
        } else {
            String mvar_0 = product.invalid0();
            if (mvar_0 != null) {
                throw new IllegalArgumentException("Invalid input parameter, cause " + mvar_0);
            } else if (price == null) {
                throw new IllegalArgumentException("price error, cause price is null");
            } else if (price < 0.0D) {
                throw new IllegalArgumentException("price error, cause price less than 0.0");
            } else {
                System.out.println(product);
                System.out.println(price);
            }
        }
    }
}
```