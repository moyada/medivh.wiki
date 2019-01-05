```
import io.moyada.medivh.annotation.SizeRule;

import java.util.List;
import java.util.Map;

public class Capacity {
    public Capacity() {
    }

    public Capacity(String type, boolean counters) {
        this.type = type;
    }

    @SizeRule(min = 0, max = 50)
    private String type;

    @SizeRule(min = 1)
    private byte[] getTypes() {
        return new byte[0];
    }

    @SizeRule(max = 200)
    private List<Counter> counters;

    @SizeRule(min = 10, max = 10)
    public Map<String, Integer> getEntry() {
        return new HashMap<String, Integer>();
    }
}
```

## After Compiled

```
import java.util.List;
import java.util.Map;

public class Capacity {
    private String type;
    private List<Counter> counters;

    public Capacity() {
    }

    public Capacity(String type, boolean counters) {
        this.type = type;
    }

    private byte[] getTypes() {
        return new byte[0];
    }

    public Map<String, Integer> getEntry() {
        return new HashMap();
    }

    public String invalid0() {
        if (this.getEntry() == null) {
            return "getEntry() is null";
        } else if (this.getEntry().size() != 10) {
            return "getEntry() cannot equals 10";
        } else if (this.getTypes() == null) {
            return "getTypes() is null";
        } else if (this.getTypes().length < 1) {
            return "getTypes().length less than 1";
        } else if (this.type == null) {
            return "type is null";
        } else if (this.type.length() > 50) {
            return "type.length() great than 50";
        } else if (this.type.length() < 0) {
            return "type.length() less than 0";
        } else if (this.counters == null) {
            return "counters is null";
        } else {
            return this.counters.size() > 200 ? "counters.size() great than 200" : null;
        }
    }
}
```