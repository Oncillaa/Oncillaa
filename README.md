# 👋 Привет, я Oncillaa

OSINT-специалист, реверсивный инженер и C# разработчик. Специализируюсь на анализе открытых данных, обратной разработке ПО и создании инструментов для кибербезопасности.

---

## 🛠 Технологии

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=for-the-badge&logo=.net&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

![IDA Pro](https://img.shields.io/badge/IDA_Pro-0078D4?style=for-the-badge&logo=hex-rays&logoColor=white)
![Ghidra](https://img.shields.io/badge/Ghidra-4B0082?style=for-the-badge&logo=ghidra&logoColor=white)
![dnSpy](https://img.shields.io/badge/dnSpy-6A0DAD?style=for-the-badge&logo=.net&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=for-the-badge&logo=burp-suite&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-008C99?style=for-the-badge&logo=metasploit&logoColor=white)

---

## 📁 Featured Projects

### C2 Framework (в разработке)

![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=c-sharp&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat&logo=.net&logoColor=white)
![SignalR](https://img.shields.io/badge/SignalR-512BD4?style=flat&logo=signalr&logoColor=white)

Полноценный C2-фреймворк для управления агентами с асинхронной архитектурой, шифрованием трафика (AES+ChaCha20), модульной системой плагинов и веб-интерфейсом на Blazor.

- Многопоточное управление десятками агентов
- Обход EDR через кастомные загрузчики (PE-патчинг, DLL-инжект)
- Встроенный анализатор трафика для выявления аномалий
- Интеграция с Telegram API для удалённого управления

```csharp
public class AgentManager
{
    private readonly ConcurrentDictionary<string, Agent> _agents;
    private readonly AesEncryption _crypto;
    
    public async Task<CommandResult> ExecuteCommandAsync(string agentId, string command)
    {
        var agent = _agents.GetValueOrDefault(agentId);
        if (agent == null) throw new AgentNotFoundException(agentId);
        
        var encrypted = _crypto.Encrypt(command);
        var response = await agent.SendAsync(encrypted);
        return CommandResult.Parse(response);
    }
}
```

---

OSINT-платформа

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

Модульная система для сбора и корреляции данных из 30+ источников (Telegram, VK, WHOIS, DNS, утечки баз данных, форумы).

· Автоматическое построение графа связей (на основе Neo4j)
· Поиск по фото (реверс-поиск + Exif-анализ с вытягиванием геотегов)
· Экспорт в Maltego GraphML и JSON
· Асинхронное распараллеливание запросов с ротацией прокси (SOCKS5/HTTP)

```python
class OsintEngine:
    def __init__(self):
        self.modules = []
        self.proxy_pool = ProxyPool()
        self.graph = nx.Graph()
    
    async def investigate(self, target: str) -> InvestigationReport:
        tasks = [module.collect(target) for module in self.modules]
        results = await asyncio.gather(*tasks)
        return self._process_results(results)
```

---

.NET Reverse Engineering Toolkit

![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=c-sharp&logoColor=white)
![dnLib](https://img.shields.io/badge/dnLib-6A0DAD?style=flat&logo=.net&logoColor=white)

Инструмент для статического и динамического анализа .NET-сборок.

· Распаковка обфусцированных Assembly (Obfuscar, ConfuserEx, Agile.NET)
· Восстановление строк через дешифрацию (инфертип, эксплойт)
· Патчинг IL-кода на лету (инжект хуков, снятие проверок)
· Динамическое трассирование через CLR-профайлер

```csharp
public class AssemblyPatcher
{
    public void PatchMethod(MethodDefinition method, OpCode target, OpCode replacement)
    {
        var il = method.Body.GetILProcessor();
        for (int i = 0; i < il.Body.Instructions.Count; i++)
        {
            if (il.Body.Instructions[i].OpCode == target)
            {
                il.Body.Instructions[i].OpCode = replacement;
            }
        }
    }
}
```

---

Traffic Analyzer with C2 Detection

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=c%2B%2B&logoColor=white)
![libpcap](https://img.shields.io/badge/libpcap-3D3D3D?style=flat&logo=pcap&logoColor=white)

Высокопроизводительный сниффер с детектированием аномалий и C2-паттернов.

· Асинхронный захват пакетов (libpcap + eBPF)
· Глубокий анализ TLS-рукопожатий и извлечение JA3/SHA1
· Обнаружение beaconing-интервалов через FFT-анализ
· Восстановление потоков и поиск сигнатур в полезной нагрузке

```cpp
class TrafficAnalyzer {
public:
    void analyze_packet(const u_char* packet, size_t len) {
        auto eth = reinterpret_cast<const ethhdr*>(packet);
        if (eth->h_proto == htons(ETH_P_IP)) {
            auto ip = reinterpret_cast<const iphdr*>(packet + sizeof(ethhdr));
            if (ip->protocol == IPPROTO_TCP) {
                tcp_analyzer_.analyze(packet, len);
            }
        }
    }
};
```

---

CyberLab — Платформа обучения кибербезопасности

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

Интерактивная веб-платформа для изучения кибербезопасности в стиле TryHackMe.

· 6 тематических комнат: основы ИБ, криптография, веб-уязвимости, сети, форензика, Linux
· 30+ заданий с системой очков и рейтинга
· Хеширование паролей (PBKDF2-SHA256), защита от SQLi и XSS
· Адаптивный тёмный интерфейс с анимациями

```python
@app.route('/api/check_answer', methods=['POST'])
@api_login_required
def check_answer():
    data = request.get_json()
    task = find_task(data['room_id'], data['task_id'])
    
    if data['answer'].strip().lower() == task['answer'].lower():
        db.mark_task_completed(current_user.id, data['room_id'], data['task_id'])
        db.add_points(current_user.id, task['points'])
        return jsonify({"correct": True, "message": f"Правильно! +{task['points']} очков!"})
    return jsonify({"correct": False, "message": "Неправильный ответ"})
```

---

CVE Scanner (C#)

![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=c-sharp&logoColor=white)
![Nuclei](https://img.shields.io/badge/Nuclei-4B8BBE?style=flat&logo=nuclei&logoColor=white)

Высокопроизводительный сканер уязвимостей с поддержкой пользовательских PoC-скриптов на Python, интеграцией с Shodan и CVE-базами.

· Многопоточное сканирование до 1000 хостов/сек
· Автоматический парсинг CVE из NVD/NIST
· Поддержка пользовательских шаблонов (YAML + Python)
· Веб-интерфейс для управления сканированиями

```csharp
public class CveScanner
{
    private readonly HttpClient _client;
    private readonly ConcurrentBag<CveResult> _results;
    
    public async Task ScanAsync(string target, CveFilter filter)
    {
        var tasks = filter.Cves.Select(cve => CheckVulnerability(target, cve));
        await Parallel.ForEachAsync(tasks, new ParallelOptions { MaxDegreeOfParallelism = 50 },
            async (task, token) => {
                var result = await task;
                _results.Add(result);
            });
    }
}
```

---

Web Bruteforcer Pro

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat&logo=selenium&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)

Промышленный брутфорс с поддержкой CAPTCHA-решения (через ML-модель), ротацией прокси и обходом антибот-систем.

· ML-модель для решения текстовых и изображений CAPTCHA (CNN + OCR)
· Асинхронные запросы через aiohttp с ротацией User-Agent
· Обход CSRF-токенов и многофакторной защиты
· Выгрузка результатов в Elasticsearch для анализа

```python
class BruteforceEngine:
    def __init__(self):
        self.captcha_solver = CaptchaSolver()
        self.session_manager = SessionManager()
        self.proxy_manager = ProxyManager()
    
    async def attack(self, target: str, wordlist: list) -> Credential:
        async with aiohttp.ClientSession() as session:
            for attempt in self._rate_limited_attempts(wordlist):
                proxy = await self.proxy_manager.get_proxy()
                async with session.post(target, data=attempt, proxy=proxy) as resp:
                    if resp.status == 200:
                        return Credential(attempt['login'], attempt['password'])
```

---

📊 Статистика активности

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Oncillaa&show_icons=true&theme=dark&count_private=true&hide_border=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Oncillaa&layout=compact&theme=dark&langs_count=6&hide_border=true)
![GitHub Streak](https://streak-stats.demolab.com/?user=Oncillaa&theme=dark&hide_border=true)

---

🔥 Трофеи

![Trophies](https://github-profile-trophy.vercel.app/?username=Oncillaa&theme=onedark&no-frame=true&row=2&column=3)

---

📈 График активности

![Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=Oncillaa&theme=react-dark)

---

🔐 Мои принципы

«Чтобы защитить систему — сначала научись её ломать»

· Реверсивный инжиниринг — это не взлом, это понимание
· OSINT — это не шпионаж, это анализ общедоступного
· Этичный подход: все инструменты используются только в разрешённых средах

---

📫 Связь

[![Telegram](https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Gogoll_1)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:graevartem0@gmail.com)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/oncillaa)

---

🎯 Цели на 2026

☑ Довести C2 Framework до рабочего прототипа
☐ Написать модуль для автоматического извлечения конфигов из малвари (C#/Rust)
☐ Изучить Rust для низкоуровневых загрузчиков
☐ Написать IDA Pro плагин для анализа .NET-сборок
☐ Найти первую работу Junior RE/OSINT
☐ Выступить с докладом на профильной конференции (ZeroNights/Offzone)

---

📌 Pinned-репозитории

[![CyberLab](https://github-readme-stats.vercel.app/api/pin/?username=Oncillaa&repo=cyberlab&theme=dark)](https://github.com/Oncillaa/cyberlab)
[![C2 Framework](https://github-readme-stats.vercel.app/api/pin/?username=Oncillaa&repo=c2-framework&theme=dark)](https://github.com/Oncillaa/c2-framework)
[![OSINT Platform](https://github-readme-stats.vercel.app/api/pin/?username=Oncillaa&repo=osint-platform&theme=dark)](https://github.com/Oncillaa/osint-platform)
[![RE Toolkit](https://github-readme-stats.vercel.app/api/pin/?username=Oncillaa&repo=reverse-toolkit&theme=dark)](https://github.com/Oncillaa/reverse-toolkit)
[![Traffic Analyzer](https://github-readme-stats.vercel.app/api/pin/?username=Oncillaa&repo=traffic-analyzer&theme=dark)](https://github.com/Oncillaa/traffic-analyzer)
[![CVE Scanner](https://github-readme-stats.vercel.app/api/pin/?username=Oncillaa&repo=cve-scanner-csharp&theme=dark)](https://github.com/Oncillaa/cve-scanner-csharp)
[![Web Bruteforcer](https://github-readme-stats.vercel.app/api/pin/?username=Oncillaa&repo=web-bruteforcer-pro&theme=dark)](https://github.com/Oncillaa/web-bruteforcer-pro)

---

⚠️ Примечание: Все проекты в этом профиле созданы для изучения методов защиты и тестирования в контролируемых средах. Использование вне закона — ответственность пользователя.
