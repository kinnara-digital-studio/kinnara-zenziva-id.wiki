Welcome to the kinnara-zenziva-net wiki!

### Get Balance Check
Implementation of https://console.zenziva.net/dashboard/api/#cek-kredit

#### Example

```java
final ZenzivaClient client = new ZenzivaClient.Builder()
        .setAccount(new ApiAccount(USER_KEY, API_KEY))
        .build();

try {
    final BalanceResponse response = client.executeGetBalanceCheck();
    System.out.println("Balance : " + response.getBalance());
    System.out.println("Status : " + response.getStatus());
    System.out.println("Text : " + response.getText());
} catch (RequestException | ResponseException e) {
    throw new RuntimeException(e);
}
```
