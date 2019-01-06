```
import io.moyada.medivh.annotation.Return;

public class CaseReturn {

    public boolean exist(@Return("false") @NotNull String name,
                         @NumberRule(min = "0") Double price) {
        System.out.println(name);
        System.out.println(price);
        return true;
    }

    public int count(@Return("0") @NumberRule(min = "0") Double price) {
        return 1000;
    }

    public Capacity get(@Return("null") @NotBlank String name,
                        @Return({"null", "true"}) @NumberRule(min = "0") byte type) {
        return new Capacity();
    }

    public Product find(@Return(type = Item.class) @NotBlank String name) {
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
public class CaseReturn {
    public CaseReturn() {
    }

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
        } else if (isBlank(name)) {
            return null;
        } else {
            return type < 0 ? new Capacity((String)null, true) : new Capacity();
        }
    }

    public Product find(String name) {
        if (name == null) {
            return new CaseReturn.Item();
        } else {
            return isBlank(name) ? new CaseReturn.Item() : null;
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