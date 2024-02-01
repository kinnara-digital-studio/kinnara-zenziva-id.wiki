# Welcome to the kinnara-zenziva-id wiki!

## Descriptions
API Connection helper for https://zenziva.id.

Java code helper to send SMS and Whatsapp messages using [Zenziva](https://zenziva.id).

## Implementations

Edit `pom.xml`, add dependency into your maven project

```xml
</dependencies>
    <dependency>
        <groupId>com.kinnarastudio</groupId>
        <artifactId>kinnara-zenziva-net</artifactId>
        <version>1.0.0</version>
    </dependency>
</dependencies>
```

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

### Post Regular SMS

#### Example

```java
final ZenzivaClient client = new ZenzivaClient.Builder()
        .setAccount(new ApiAccount(USER_KEY, API_KEY))
        .build();

try {
    final RegularSmsResponse response = client.executePostRegularSms(TO, MESSAGE);
    System.out.println("Message ID : " + response.getMessageId());
    System.out.println("To : " + response.getTo());
    System.out.println("Status : " + response.getStatus());
    System.out.println("Text : " + response.getText());
} catch (RequestException | ResponseException e) {
    throw new RuntimeException(e);
}
```

### Post Regular Whatsapp

#### Example

```java
final ZenzivaClient client = new ZenzivaClient.Builder()
        .setAccount(new ApiAccount(USER_KEY, API_KEY))
        .build();

try {
    final RegularWhatsappResponse response = client.executePostRegularWhatsapp(TO, MESSAGE);
    System.out.println("Message ID : " + response.getMessageId());
    System.out.println("To : " + response.getTo());
    System.out.println("Status : " + response.getStatus());
    System.out.println("Text : " + response.getText());
} catch (RequestException | ResponseException e) {
    throw new RuntimeException(e);
}
```

## Version History
1.0.0
- Implement Regular SMS API
- Implement Regular Whatsapp API
- Implement check balance API

## Todo
- Implement Masked SMS API
- Implement Official Whatsapp API
