Use interface requirement JDK1.8 or higher.

```
import io.moyada.medivh.annotation.NotBlank;
import io.moyada.medivh.annotation.NumberRule;
import io.moyada.medivh.annotation.SizeRule;

import java.util.List;

public interface Handler {

    @NumberRule(min = "0")
    int getId();

    @NotBlank
    String getType();

    @SizeRule(min = 0, max = 20)
    List<Param> getParams();
}
```

## After Compiled

```
import io.moyada.medivh.support.Util;
import java.util.List;

public interface Handler {
    int getId();

    String getType();

    List<Param> getParams();

    default String invalid0() {
        if (this.getId() < 0) {
            return "getId() less than 0";
        } else if (this.getType() == null) {
            return "getType() is null";
        } else if (Util.isBlank(this.getType())) {
            return "getType() is blank";
        } else if (this.getParams() == null) {
            return "getParams() is null";
        } else if (this.getParams().size() > 20) {
            return "getParams().size() great than 20";
        } else {
            return this.getParams().size() < 0 ? "getParams().size() less than 0" : null;
        }
    }
}
```