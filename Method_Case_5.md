```
public class Case5 {

    public Result get(@Return(value = {"404", "not fount"}, type = MsgResult.class) @NotNull String name) {
        return null;
    }

    interface Result {

        boolean isSuccess();
    }

    static class MsgResult implements Result {

        public MsgResult(int code, String msg) {
            this.code = code;
            this.msg = msg;
        }

        int code;

        String msg;

        @Override
        public boolean isSuccess() {
            return code == 200;
        }
    }
}
```

## After Compiled

```
public class Case5 {
    public Case5() {
    }

    public Case5.Result get(String name) {
        return name == null ? new Case5.MsgResult(404, "not fount") : null;
    }

    static class MsgResult implements Case5.Result {
        int code;
        String msg;

        public MsgResult(int code, String msg) {
            this.code = code;
            this.msg = msg;
        }

        public boolean isSuccess() {
            return this.code == 200;
        }
    }

    interface Result {
        boolean isSuccess();
    }
}
```