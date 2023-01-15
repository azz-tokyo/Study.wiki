## filter（ラムダ式なし・ローカルクラスでインターフェース実装）
```
public class Main {
    public static void main(String[] args) {
        List<String> titles = createDate();

        PredicateImp filterCondition = new PredicateImp();
        List<String> filtered = titles.stream()
                .filter(filterCondition)
                .collect(Collectors.toList());
        System.out.println(filtered);
    }

    private static List<String> createDate() {
        List<String> titles = new ArrayList<>();
        titles.add("X");
        titles.add("Y");
        titles.add("Sword");
        titles.add("Shield");
        titles.add("Scarlet");
        titles.add("Violet");
        titles.add("Sun");
        titles.add("Moon");
        return titles;
    }

    private static class PredicateImp implements Predicate<String> {
        @Override
        public boolean test(String title) {
            return title.length() >= 5;
        }
    }
}
```

実行結果
```
[Sword, Shield, Scarlet, Violet]
```

## filter（ラムダ式なし・無名クラスで実装）
```
public class Main {
    public static void main(String[] args) {
        List<String> titles = createDate();

        List<String> filtered = titles.stream()
                .filter(new Predicate<String>() {
                    @Override
                    public boolean test(String title) {
                        return title.length() >= 5;
                    }
                })
                .collect(Collectors.toList());
        System.out.println(filtered);
    }

    private static List<String> createDate() {
        List<String> titles = new ArrayList<>();
        titles.add("X");
        titles.add("Y");
        titles.add("Sword");
        titles.add("Shield");
        titles.add("Scarlet");
        titles.add("Violet");
        titles.add("Sun");
        titles.add("Moon");
        return titles;
    }
}
```

実行結果
```
[Sword, Shield, Scarlet, Violet]
```

## filter（ラムダ式）
```
public class Main {
    public static void main(String[] args) {
        List<String> titles = createDate();

        List<String> filtered = titles.stream()
                .filter(title -> title.length() >= 5)
                .collect(Collectors.toList());
        System.out.println(filtered);
    }

    private static List<String> createDate() {
        List<String> titles = new ArrayList<>();
        titles.add("X");
        titles.add("Y");
        titles.add("Sword");
        titles.add("Shield");
        titles.add("Scarlet");
        titles.add("Violet");
        titles.add("Sun");
        titles.add("Moon");
        return titles;
    }
```

実行結果
```
[Sword, Shield, Scarlet, Violet]
```
