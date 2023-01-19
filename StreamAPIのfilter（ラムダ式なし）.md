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
無名クラス（匿名クラス）：クラスの定義、インスタンス化を一度に行うことができる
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
ラムダ式：無名クラスからインスタンス化するクラス名やメソッド名を省略したもの<br>
省略しない書き方は( 引数 ) -> { 処理 }<br>
引数や戻り値の型は型推論されるので指定不要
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
