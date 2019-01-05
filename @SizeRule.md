```
import io.moyada.medivh.annotation.SizeRule;

import java.util.List;
import java.util.Map;

public class Capacity {

    @SizeRule(min = 0, max = 50)
    private String type;

    @SizeRule(min = 1)
    private byte[] types;

    @SizeRule(max = 200)
    private List<Counter> counters;

    @SizeRule(min = 10, max = 10)
    private Map<String, Integer> entries;
}
```

## After Compiled

```
import java.util.List;
import java.util.Map;

public class Capacity {
    private String type;
    private byte[] types;
    private List<Counter> counters;
    private Map<String, Integer> entries;

    public Capacity() {
    }

    public String invalid0() {
        if (this.type == null) {
            return "type is null";
        } else if (this.type.length() > 50) {
            return "type.length() great than 50";
        } else if (this.type.length() < 0) {
            return "type.length() less than 0";
        } else if (this.types == null) {
            return "types is null";
        } else if (this.types.length < 1) {
            return "types.length less than 1";
        } else if (this.entries == null) {
            return "entries is null";
        } else if (this.entries.size() != 10) {
            return "entries cannot equals 10";
        } else if (this.counters == null) {
            return "counters is null";
        } else {
            return this.counters.size() > 200 ? "counters.size() great than 200" : null;
        }
    }
}
```