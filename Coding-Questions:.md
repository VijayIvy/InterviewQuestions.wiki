* This program will get compile or not

public class Main {
  void readCard(int cno) throws Exception {
    System.out.println("Reading Card");
  }
  void checkCard(int cardno) throws RuntimeException {
    System.out.println("Checking Card");
  }
  public static void main(String[] args) {
    Main t = new Main();
    int cardNo = 1234;
    t.checkCard(cardNo); //Line-2 
    t.readCard(cardNo); //Line-3 
  }
}

*
Map<Integer,String> map1 = new HashMap<>();
//ID, Name

Map<Integer,String> map2 = new HashMap<>();
//ID, Address

map1.put(1,"Kiran");
map1.put(2,"Amol");
map1.put(3,"Vishal");

map2.put(1,"Mumbai");
map2.put(2,"Thane");
map2.put(3,"Pune");

/* OUTPUT
ID, Name, Address
--------------------
1, Kiran, Mumbai
2, Amol, Thane
3, Vishal, Pune
*/