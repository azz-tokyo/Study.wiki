```
public class Main {
    public static void main(String[] args) {
        List<String> titles = createDate();

        List<String> filtered = new ArrayList<>();
        for (String title : titles) {
            if (title.length() >= 5) {
                filtered.add(title);
            }
        }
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