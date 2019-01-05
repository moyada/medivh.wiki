```
import io.moyada.medivh.annotation.NotBlank;
import io.moyada.medivh.annotation.Nullable;
import io.moyada.medivh.annotation.SizeRule;

import java.util.List;

public class Product {

    private String name;

    @Nullable
    @NotBlank
    private String type;

    @Nullable
    @SizeRule(min = 0)
    private List<Capacity> total;
}
```

## After Compiled

```
import io.moyada.medivh.support.Util;
import java.util.List;

public class Product {
    private String name;
    private String type;
    private List<Capacity> total;

    public Product() {
    }

    public String invalid0() {
        if (this.type != null && Util.isBlank(this.type)) {
            return "type is blank";
        } else if (this.total != null && this.total.size() < 0) {
            return "total.size() less than 0";
        } else {
            return this.name == null ? "name is null" : null;
        }
    }
}
```