# SS06 - EX4: System Prompt va Slot Filling voi Chat Memory

## System Prompt

System Prompt nam trong `BankingAgentController.systemPrompt()` va dat agent vao vai giao dich vien ngan hang can trong.

No bat buoc agent:

- Trich xuat `senderAccountId`, `receiverAccountNumber`, `bankCode`, `amount`.
- Khong goi `bankTransferTool` neu thieu bat ky slot bat buoc nao.
- Khong tu bia thong tin giao dich.
- Hoi lai nguoi dung neu thieu thong tin.
- Chi khi du thong tin moi kich hoat tool chuyen tien.

## Chat Memory

`ChatMemoryConfig` tao bean:

```java
new InMemoryChatMemory()
```

Controller gan memory vao ChatClient:

```java
.defaultAdvisors(new MessageChatMemoryAdvisor(chatMemory))
```

Moi request co `conversationId`. Neu client khong truyen, server tu tao UUID va tra lai trong response.

```java
advisor.param("chat_memory_conversation_id", safeConversationId)
```

Nho co memory, agent co the nho rang nguoi dung da noi "Chuyen giup toi 100k" o luot truoc, sau do khi nguoi dung bo sung "Tai khoan nhan la 123456 ngan hang Techcombank", agent co the ghep thong tin va tiep tuc slot filling.

## Minh chung doi thoai

Luot 1:

```text
User: Chuyen giup toi 100k
Agent: Anh/chị vui lòng cung cấp tài khoản nguồn, số tài khoản nhận và ngân hàng nhận để em hỗ trợ chuyển khoản.
```

Luot 2:

```text
User: Tai khoan nguon ACC-123, tai khoan nhan la 123456 ngan hang Techcombank
Tool log: SS06_EX4 bankTransferTool invoked sender=ACC-123, receiver=123456, bankCode=TCB, amount=100000
Agent: Giao dịch chuyển tiền thành công. Mã giao dịch TXN-...
```

## Source chinh

- `src/main/java/com/rikkei/pay/agent/BankingAgentController.java`
- `src/main/java/com/rikkei/pay/agent/ChatMemoryConfig.java`
- `src/main/java/com/rikkei/pay/agent/BankTransferToolConfig.java`

## GitHub

Tao repository rieng cho bai nay va day thu muc `SS06/EX_4` len GitHub.
"# SS06_EX_4" 
