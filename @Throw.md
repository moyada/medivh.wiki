
```
public class Example {

    public void run(@Throw Person name) {
        System.out.println(name);
    }

    class Person {

        @NonNull
        private String name;

        @NumberRule(min = "0", max = "500")
        private int age;
    }
}
```

<center>After Compiled</center>

```
import io.moyada.medivh.support.Util;

public class Example {
    public Example() {
    }

    public void run(Example.Person name) {
        if (name == null) {
            throw new IllegalArgumentException("Invalid input parameter, cause name is null");
        } else {
            String mvar_0 = name.invalid0();
            if (mvar_0 != null) {
                throw new IllegalArgumentException("Invalid input parameter, cause " + mvar_0);
            } else {
                System.out.println(name);
            }
        }
    }

    class Person {
        private String name;
        private int age;

        Person() {
        }

        public String invalid0() {
            if (this.name == null) {
                return "name is null";
            } else if (Util.isBlank(this.name)) {
                return "name is blank";
            } else if (this.age > 500) {
                return "age great than 500";
            } else {
                return this.age < 0 ? "age less than 0" : null;
            }
        }
    }
}
```
