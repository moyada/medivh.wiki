```
import io.moyada.medivh.annotation.Return;

public class CaseReturn {

    public boolean exist(@Return("false") @NotNull String name,
                         @NumberRule(min = "0") Double price) {
        System.out.println(name);
        System.out.println(price);
        return true;
    }

    @Return("0")
    public int count(@NumberRule(min = "0") Double price) {
        return 1000;
    }

    @Return("null")
    public Capacity get(@NotBlank String name,
                       @Return({"test", "true"}) @NumberRule(min = "0") byte type) {
        return new Capacity();
    }

    @Return("null")
    public Product find(@NotBlank String name,
                       @Return(type = Item.class) @NumberRule(min = "0") byte type) {
        return null;
    }

    static class Item implements Product {

        @Override
        public String getName() {
            return null;
        }

        @Override
        public String getType() {
            return null;
        }

        @Override
        public List<Capacity> total() {
            return null;
        }
    }
}
```

## After Compiled

```
import io.moyada.medivh.support.Util;
import java.util.List;

public class CaseReturn {
    public CaseReturn() {
    }

    public boolean exist(String name, Double price) {
        if (name == null) {
            return false;
        } else {
            System.out.println(name);
            System.out.println(price);
            return true;
        }
    }

    public int count(Double price) {
        if (price == null) {
            return 0;
        } else {
            return price < 0.0D ? 0 : 1000;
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

    public Product find(String name, byte type) {
        if (name == null) {
            return null;
        } else if (Util.isBlank(name)) {
            return null;
        } else {
            return type < 0 ? new CaseReturn.Item() : null;
        }
    }

    static class Item implements Product {
        Item() {
        }

        public String getName() {
            return null;
        }

        public String getType() {
            return null;
        }

        public List<Capacity> total() {
            return null;
        }
    }
}
```