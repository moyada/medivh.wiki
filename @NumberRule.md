```
import io.moyada.medivh.annotation.NumberRule;

public class Counter {

    @NumberRule(min = "0", max = "1000")
    private int count;

    @NumberRule(min = "20.5", max = "100")
    private Double lastest;

    @NumberRule(min = "1", max = "1")
    private byte type;
}
```

## After Compiled


```
public class Counter {
    private int count;
    private Double lastest;
    private byte type;

    public Counter() {
    }

    public String invalid0() {
        if (this.type != 1) {
            return "type cannot equals 1";
        } else if (this.lastest == null) {
            return "lastest is null";
        } else if (this.lastest > 100.0D) {
            return "lastest great than 100.0";
        } else if (this.lastest < 20.5D) {
            return "lastest less than 20.5";
        } else if (this.count > 1000) {
            return "count great than 1000";
        } else {
            return this.count < 0 ? "count less than 0" : null;
        }
    }
}
```