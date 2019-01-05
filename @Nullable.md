```
import io.moyada.medivh.annotation.NotBlank;
import io.moyada.medivh.annotation.Nullable;
import io.moyada.medivh.annotation.SizeRule;

import java.util.List;

public interface Product {

    String getName();

    @Nullable
    @NotBlank
    String getType();

    @Nullable
    @SizeRule(min = 0)
    List<Capacity> total();
}
```

## After Compiled

```
import io.moyada.medivh.support.Util;
import java.util.List;

public interface Product {
    String getName();

    String getType();

    List<Capacity> total();

    default String invalid0() {
        if (this.getName() == null) {
            return "getName() is null";
        } else if (this.getType() != null && Util.isBlank(this.getType())) {
            return "getType() is blank";
        } else {
            return this.total() != null && this.total().size() < 0 ? "total().size() less than 0" : null;
        }
    }
}
```