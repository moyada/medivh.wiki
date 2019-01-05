```
public class Example {

    public boolean save(@Return("false") Person name) {
        System.out.println(name);
        return true;
    }

    class Person {

        @NotBlank
        private String name;

        @NumberRule(min = "0", max = "500")
        private int age;
    }
}
```

## After Compile

```
public class Example {
    public Example() {
    }

    public boolean save(Example.Person name) {
        if (name == null) {
            return false;
        } else {
            String mvar_0 = name.invalid0();
            if (mvar_0 != null) {
                return false;
            } else {
                System.out.println(name);
                return true;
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

