# Enter.GE Remote Diagnostic

**ქართულად ↓ · [English](#english)**

Enter.GE-ს დისტანციური დიაგნოსტიკის კლიენტი. Enter.GE არის IT მომსახურება თელავსა და კახეთში ([enter.ge](https://enter.ge/remote/), 598 127 001).

პროგრამას პაროლი და ინსტალაცია არ სჭირდება. გაშვებისას ეკრანზე **ერთჯერად სესიის კოდს** აჩვენებს. ამ კოდს ტელეფონით უკარნახებთ Enter.GE-ს ტექნიკოსს, და ის ხელოვნური ინტელექტის დახმარებით ამოწმებს სისტემას: დისკებს, სერვისებს, ქსელს და შეცდომებს.

- **ყოველი ბრძანება და შედეგი** პროგრამის ფანჯარაში ჩანს და ლოკალურ ჟურნალში იწერება (`ostati-data/`, პროგრამის გვერდით).
- **Esc** სესიას ნებისმიერ დროს წყვეტს. პროგრამის დახურვის შემდეგ კავშირი აღარ არსებობს.
- კოდი ერთჯერადია და 10 წუთში უქმდება. სესია მაქსიმუმ 6 საათს გრძელდება.
- კავშირი მხოლოდ Enter.GE-ს სერვერთანაა და დაშიფრულია (TLS). ინტერნეტის წყვეტისას თავისით აღდგება.
- მუშაობს საქართველოდან.

> ⚠️ კოდი მხოლოდ მაშინ უკარნახეთ, როცა **თქვენ თავად** დაურეკეთ Enter.GE-ს. თუ უცნობი პირი გირეკავთ და ამ პროგრამის გაშვებას გთხოვთ, ეს თაღლითობაა.

## ჩამოტვირთვა

[**Releases → უახლესი ვერსია**](https://github.com/b1ch1k0/enterge-diagnostic/releases/latest)

| სისტემა | ფაილი |
|---|---|
| Windows 10 / 11 (64-bit) | `EnterGE-Diagnostic.exe` |
| Windows 7 (64-bit) | `EnterGE-Diagnostic-Win7.exe` |
| Linux x86_64 | `EnterGE-Diagnostic-linux-amd64` |
| Linux ARM64 (Raspberry Pi 4/5 და სხვ.) | `EnterGE-Diagnostic-linux-arm64` |

## Linux-ზე გაშვება

```bash
curl -fLo EnterGE-Diagnostic https://github.com/b1ch1k0/enterge-diagnostic/releases/latest/download/EnterGE-Diagnostic-linux-amd64
chmod +x EnterGE-Diagnostic
sudo ./EnterGE-Diagnostic
```

- ARM-ზე (`uname -m` აჩვენებს `aarch64`-ს) ბმულში `amd64` შეცვალეთ `arm64`-ით.
- `curl` თუ არ გაქვთ, გამოიყენეთ `wget -O EnterGE-Diagnostic <ბმული>`.
- `sudo` სრული შემოწმებისთვისაა საჭირო. მის გარეშეც იმუშავებს, მაგრამ ზოგი შემოწმება შეზღუდული იქნება.

## Windows-ზე გაშვება

ორჯერ დააწკაპუნეთ ფაილზე და Windows-ის შეკითხვაზე დააჭირეთ **Yes**. თუ გამოჩნდა „Windows protected your PC“, დააჭირეთ **More info → Run anyway**.

## ფაილის გადამოწმება

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

---

## English

Remote diagnostic client for **Enter.GE**, IT services in Telavi and Kakheti, Georgia ([enter.ge](https://enter.ge/remote/)).

The client needs no password and no installation. When you run it, it shows a **one-time session code**. Read that code to your Enter.GE technician over the phone, and they diagnose the system with AI assistance.

- **Every command and its result** is shown in the window and written to a local log (`ostati-data/` next to the program).
- Press **Esc** to end the session at any time. Once the program is closed, no connection remains.
- The code is single-use and expires after 10 minutes. A session lasts at most 6 hours.
- The program connects outbound only, to Enter.GE's server, over TLS. It reconnects automatically if the internet drops.
- The service is available from Georgia only.

> ⚠️ Only share the code when **you** called Enter.GE. If a stranger calls and asks you to run this program, it is a scam.

### Linux

```bash
curl -fLo EnterGE-Diagnostic https://github.com/b1ch1k0/enterge-diagnostic/releases/latest/download/EnterGE-Diagnostic-linux-amd64
chmod +x EnterGE-Diagnostic
sudo ./EnterGE-Diagnostic
```

Use `-linux-arm64` on ARM64 (`uname -m` → `aarch64`).

### Windows

Double-click the file and answer **Yes** to the UAC prompt. If SmartScreen appears, choose **More info → Run anyway**.

© 2026 Enter.GE
