```
import io.moyada.medivh.annotation.*;

@Throw
public class CaseInherit {

    public boolean save(@NotNull String name,
                        @Throw(NumberFormatException.class) @NumberRule(min = "0.0") double price,
                        boolean putaway) {
        System.out.println(name);
        System.out.println(price);
        System.out.println(putaway);
        return true;
    }

    @Return("null")
    public Capacity get(@NotBlank String name,
                        @Return({"test", "true"}) @NumberRule(min = "0") byte type) {
        return new Capacity();
    }

    @Variable("tmp0")
    @Throw(value = IllegalStateException.class, message = "price error")
    public void update(Product product,
                       @NumberRule(min = "0.0") Double price) {
        System.out.println(product);
        System.out.println(price);
    }


    public boolean exist(Product product) {
        return true;
    }

    @Exclusive
    public int count(Product product) {
        return 1000;
    }
}
```

## After Compiled

```
import io.moyada.medivh.support.Util;

public class CaseInherit {
    public CaseInherit() {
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

    public Capacity get(String name, byte type) {
        if (name == null) {
            return null;
        } else if (Util.isBlank(name)) {
            return null;
        } else {
            return type < 0 ? new Capacity("test", true) : new Capacity();
        }
    }

    public void update(Product product, Double price) {
        if (product == null) {
            throw new IllegalStateException("price error, cause product is null");
        } else {
            String tmp0 = product.invalid0();
            if (tmp0 != null) {
                throw new IllegalStateException("price error, cause " + tmp0);
            } else if (price == null) {
                throw new IllegalStateException("price error, cause price is null");
            } else if (price < 0.0D) {
                throw new IllegalStateException("price error, cause price less than 0.0");
            } else {
                System.out.println(product);
                System.out.println(price);
            }
        }
    }

    public boolean exist(Product product) {
        if (product == null) {
            throw new IllegalArgumentException("Invalid input parameter, cause product is null");
        } else {
            String mvar_0 = product.invalid0();
            if (mvar_0 != null) {
                throw new IllegalArgumentException("Invalid input parameter, cause " + mvar_0);
            } else {
                return true;
            }
        }
    }

    public int count(Product product) {
        if (product == null) {
            throw new IllegalArgumentException("Invalid input parameter, cause product is null");
        } else {
            String mvar_0 = product.invalid0();
            if (mvar_0 != null) {
                throw new IllegalArgumentException("Invalid input parameter, cause " + mvar_0);
            } else {
                return 1000;
            }
        }
    }
}
```