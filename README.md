# StudentPortal

## Жоба сипаттамасы

StudentPortal — студенттерді оқу мақсатында тіркеуге, тізімін көруге және Admin рөлімен басқаруға арналған ASP.NET Core MVC қолданбасы. ASP.NET Core Identity пайдаланушыны тіркеу, құпиясөзді тексеру, cookie арқылы кіру және `Admin`/`Student` рөлдерін басқару үшін қолданылады. Әдепкі дерекқор — жоба қалтасында жасалатын SQLite `studentportal.db` файлы.

## Қолданылған технологиялар

- .NET 8 / ASP.NET Core MVC, Razor Views
- ASP.NET Core Identity Entity Framework Core 8.0.22
- Entity Framework Core SQLite 8.0.22
- `Microsoft.EntityFrameworkCore.Design` 8.0.22
- SQLite — жергілікті файлдық дерекқор; жарияланатын құпия мән жоқ

## Алғышарттар

- .NET 8 SDK және .NET 8 runtime
- Git
- SQLite деректерін көру қажет болса, DB Browser for SQLite
- Миграция жасау үшін `dotnet-ef` жаһандық құралы

## Клондау және жобаны дайындау

Репозиторийдің `StudentPortal` қалтасында жоба дайын. Жаңа жобаны нөлден жасауға арналған командалар:

```powershell
dotnet new mvc --name StudentPortal --framework net8.0
cd StudentPortal
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore --version 8.0.22
dotnet add package Microsoft.EntityFrameworkCore.Sqlite --version 8.0.22
dotnet add package Microsoft.EntityFrameworkCore.Design --version 8.0.22
```

Жоба каталогына өту:

```powershell
cd StudentPortal
```

Жоба файлына пакеттер тіркелгендіктен, бұрыннан бар checkout үшін `dotnet restore` жеткілікті.

## User Secrets: бастапқы Admin

`SeedAdmin:Email` және `SeedAdmin:Password` баптаулары бастапқы Admin пайдаланушысын автоматты жасауға қолданылады. Екі мәннің біреуі жоқ не бос болса, қолданба іске қосылып, `Admin` және `Student` рөлдерін құрады, бірақ бастапқы Admin пайдаланушысын құрмайды; тіркелу мен Student сценарийлері қолжетімді болады. Admin әрекеттерін тек осы баптаулар берілгеннен кейін тексеруге болады.

```powershell
dotnet user-secrets init --project .\StudentPortal.csproj
dotnet user-secrets set "SeedAdmin:Email" "admin@example.edu" --project .\StudentPortal.csproj
dotnet user-secrets set "SeedAdmin:Password" "<ӨЗІҢІЗ ТАҢДАҒАН ҚҰПИЯСӨЗ>" --project .\StudentPortal.csproj
```

`<ӨЗІҢІЗ ТАҢДАҒАН ҚҰПИЯСӨЗ>` — әдейі жарамсыз placeholder: оны нақты таңдаған құпиясөзбен ауыстырмай команда орындалмайды. Жергілікті жерде кемінде 8 таңбалы, бас және кіші әріп, сан, арнайы таңбасы бар бірегей құпиясөз таңдаңыз. Нақты email мен құпиясөзді GitHub-қа жарияламаңыз. Өндірісте `SeedAdmin__Email` және `SeedAdmin__Password` environment variables немесе құпия басқару жүйесін қолданыңыз. User Secrets тек жергілікті Development қоймасы болып табылады; оның нақты мәндерін терминал шығысына, файлға немесе скриншотқа көшірмеңіз.

`appsettings.json` ішінде тек `Data Source=studentportal.db` сияқты құпиясыз жергілікті SQLite жолы бар. `.gitignore` дерекқор файлдарын, `bin/`, `obj/`, `appsettings.Development.json` және құпияларға арналған файлдарды елемейді.

`Program.cs` ең аз ұзындықты, сан және бас әріп талаптарын баптайды. ASP.NET Core Identity әдепкі баптауында кіші әріп (`RequireLowercase`) және арнайы таңба (`RequireNonAlphanumeric`) да талап етіледі; қолданба бұл екі әдепкі талапты өзгертпейді. Identity құпиясөзді `PasswordHasher` арқылы хэш түрінде сақтайды.

## Миграцияны құру және қолдану

`Migrations/` ішінде `InitialIdentity` миграциясы бұрыннан бар; оны қайта қоспаңыз. Жоба каталогынан EF Core 8 үйлесімді құралды орнатып, бар миграцияны қолданыңыз:

```powershell
dotnet tool install --global dotnet-ef --version 8.0.22
dotnet restore
dotnet ef database update
```

Егер құрал жаһандық деңгейде орнатылған болса, `dotnet tool update --global dotnet-ef --version 8.0.22` қолданыңыз. `dotnet ef migrations add InitialIdentity` командасын тек миграциясы жоқ жаңа жобаға бір рет орындаңыз. Қолданба іске қосылғанда да `MigrateAsync()` орындалады; `dotnet ef database update` командасы дерекқорды қолмен дайындауға мүмкіндік береді. Миграция файлдарын репозиторийде сақтаңыз.

Миграциядан кейін DB Browser for SQLite-та `studentportal.db` файлын ашып, **Database Structure** ішінен `AspNetUsers`, `AspNetRoles`, `AspNetUserRoles`, `Students` кестелерін тексеріңіз. SQL арқылы тексеру:

```sql
SELECT name
FROM sqlite_master
WHERE type = 'table'
  AND name IN ('AspNetUsers', 'AspNetRoles', 'AspNetUserRoles', 'Students');

SELECT r.Name AS RoleName, COUNT(ur.UserId) AS UserCount
FROM AspNetRoles AS r
LEFT JOIN AspNetUserRoles AS ur ON ur.RoleId = r.Id
GROUP BY r.Name;
```

## Іске қосу

Қаласаңыз, Admin құпияларын орнатқан соң:

```powershell
dotnet restore
dotnet run
```

Консольде көрсетілген HTTPS немесе HTTP мекенжайын ашыңыз. `app.UseAuthentication()` `UseRouting()`-тен кейін, `UseAuthorization()`-тан бұрын орындалады. Қолданба іске қосылғанда миграциялар орындалып, рөлдер мен конфигурация берілсе бастапқы Admin құрылады.

## Әдепкі рөлдер және қауіпсіздік

- `Admin`: бастапқы Admin-ге беріледі; студенттерді қосу, өңдеу және жоюға құқылы.
- `Student`: ашық тіркеуден өткен пайдаланушыға тек сервердегі код арқылы беріледі.
- Рөл формадан, соның ішінде жасырын өрістен қабылданбайды.
- `UserManager` пайдаланушы жазбаларын және Identity құпиясөз ережелерін басқарады; құпиясөз `PasswordHasher` арқылы тұздалған хэш түрінде сақталып, бастапқы мәтін күйінде дерекқорға түспейді.
- `SignInManager` құпиясөзді тексеріп, аутентификация cookie-сін жасайды және жояды.
- `RoleManager` `Admin`/`Student` рөлдерінің бар-жоғын тексеріп, оларды бір рет құрады.
- `IdentityDbContext<ApplicationUser>` Identity кестелерін `Students` оқу кестесімен бірге EF Core арқылы басқарады.
- `[Authorize]` кіруді, ал `[Authorize(Roles = "Admin")]` әкімші рөлін сервер жағында міндеттейді; интерфейстегі батырманы жасыру мұны алмастырмайды.
- Барлық POST әрекеттер anti-forgery қорғанысымен жабылған. Кіру кезінде `returnUrl` тек `Url.IsLocalUrl` арқылы қабылданады.
- Студент жазбаларын қабылдау үшін view model қолданылғандықтан, дерекқор моделінің артық өрістерін POST арқылы өзгертуге болмайды.

## Тестілеу қадамдары

Төмендегі HTTP және дерекқор тексерулері орындалған жоба нұсқасында жүргізілді. Нәтижелер — бақылау сәтінде тіркелді.

| Қадам | Нақты нәтиже |
|---|---|
| 1. Тіркелу бетін бос немесе жарамсыз email/қысқа құпиясөзбен жіберу. | **Өтті.** Серверлік және клиенттік валидация қатесі көрсетіліп, пайдаланушы дерекқорға жазылмады. |
| 2. Бір email-пен екінші рет тіркелу. | **Өтті.** Қайталанған email үшін `Бұл email бұрыннан тіркелген` қатесі көрсетілді; журналға құпиясөз жазылмады. |
| 3. Жаңа email-пен тіркеліп, `AspNetUserRoles` пен `AspNetRoles` кестелерін тексеру. | **Өтті.** Жаңа пайдаланушыға серверде `Student` рөлі беріліп, рөл байланысы дерекқорда көрінді. |
| 4. Шыққан күйде `/Students` мекенжайын ашу. | **Өтті.** Анонимді сұраныс `/Account/Login` бетіне `returnUrl` сақталған күйде бағытталды. |
| 5. `Student` ретінде бар студенттің `/Students/Delete/{id}` адресін тікелей ашу. | **Өтті.** Student рөлі үшін `AccessDenied` беті/403 қорғанысы көрсетілді. |
| 6. Бастапқы Admin ретінде студент тізіміндегі жоюды растау. | **Өтті.** Admin тізімді көріп, жою POST сұрауы арқылы жазбаны дерекқордан өшірді. |
| 7. GET әдісімен `/Account/Logout` мекенжайын ашу. | **Өтті.** GET logout қолжетімсіз болды; шығу тек antiforgery токені бар POST әдісімен орындалды. |
| 8. Миграциядан кейін `AspNetUsers`, `AspNetRoles`, `AspNetUserRoles`, `Students` кестелерін тексеру. | **Өтті.** Төрт кесте бар; Identity пайдаланушысы мен рөль байланысы, сондай-ақ студент деректері дерекқорда тексерілді. |

Жоғарыдағы нәтижелер 2026 жылғы орындалған lokaal интеграциялық тексеру негізінде жазылды. Құпиясөздер және нақты пайдаланушы деректері README-ге, журналға немесе скриншоттарға шығарылмады.

Тікелей URL-ді тексеруде `{id}` орнына шынымен бар Student жазбасының ID-сін қолданыңыз. Алдын ала тест дерегі жоқ болса, Admin ретінде бір студент қосыңыз.

### Студент және Identity аккаунты арасындағы байланыс

Бұл жобаның талаптарын орындау үшін `Students` жазбасы тіркелген `AspNetUsers` аккаунтымен автоматты әрі міндетті түрде байланыстырылмайды. `Students` кестесі оқу деректерін сақтайтын дербес домен моделі; `AspNetUsers` мен `AspNetUserRoles` кестелері аутентификация мен рөлдерді Identity арқылы басқарады. Сондықтан Admin `Students/Delete` әрекеті тек `Students` кестесіндегі жазбаны өшіреді, сол кездегі ашық тіркелген немесе басқа Identity аккаунтын өшірмейді.

Бұл бөліну Assignment-тегі осы талаптарға сай: Student CRUD операциялары мен Identity аккаунттарының өшуі бөлек сценарийлер ретінде қарастырылады. Егер келешекте бір Identity пайдаланушысына дәл бір Student жазбасын міндетті қосу керек болса, `Students.ApplicationUserId` Foreign Key өрісі және мұрагерлік/каскадты өшіру тәртібі қосылуы тиіс. Сонда Account және Student жазбаларының каскадты немесе транзакциялық өшуі бөлек өңделетін болады.

## Скриншоттар

Төмендегі скриншоттар жергілікті қосымшадан түсірілген:

1. [Тіркелу формасы](docs/screenshots/01-registration.png)
2. [Кіру және Student тізімі](docs/screenshots/02-login-student-list.png)
3. [Student үшін AccessDenied шектеуі](docs/screenshots/03-student-access-denied.png)
4. [Admin рөлімен тізім және жою мүмкіндігі](docs/screenshots/04-admin-access.png)

Скриншотта пароль, құпиясөз өрісі немесе нақты пайдаланушының жеке деректері көрінбесін.

## Бақылау тестінің жауаптары

Төмендегі сұрақтар мен төрт жауап нұсқасы ресми PDF-тен алынды; жауап белгілері PDF-тегі **А, Ә, Б, В** ретімен сақталды.

1. **Аутентификация мен авторизацияның айырмашылығы қандай?**
   - А) Екеуі бір ұғым
   - Ә) Аутентификация пайдаланушыны растайды, авторизация оның құқықтарын тексереді
   - Б) Аутентификация тек дерекқорда орындалады
   - В) Авторизация құпиясөзді хэштеу үшін қолданылады
   - **Дұрыс жауап: Ә.** Аутентификация пайдаланушының кім екенін растайды, ал авторизация оның құқықтарын тексереді.
2. **Identity жүйесінде пайдаланушыларды басқаратын негізгі қызмет қайсысы?**
   - А) `UserManager<TUser>`
   - Ә) `IdentityManager`
   - Б) `DbUserManager`
   - В) `AccountService`
   - **Дұрыс жауап: А.** `UserManager<TUser>` пайдаланушыны құруды, өзгертуді және рөлдерін басқаруды орындайды.
3. **Тек жүйеге кірген пайдаланушыларға қолжетімділікті шектейтін атрибут қайсысы?**
   - А) `[Secure]`
   - Ә) `[Authorize]`
   - Б) `[Protect]`
   - В) `[Identity]`
   - **Дұрыс жауап: Ә.** `[Authorize]` аутентификациядан өткен пайдаланушыларға қолжетімділікті шектейді.
4. **Жүйеге кіру және шығу операцияларын қай қызмет орындайды?**
   - А) `SignInManager<TUser>`
   - Ә) `SessionManager`
   - Б) `AuthController`
   - В) `IdentityContext`
   - **Дұрыс жауап: А.** `SignInManager<TUser>` құпиясөзді тексеріп, жүйеге кіру мен шығуды басқарады.
5. **IdentityDbContext<TUser> типінің namespace атауы қайсысы?**
   - А) `Microsoft.AspNetCore.Identity.EntityFrameworkCore`
   - Ә) `System.Security.Claims`
   - Б) `Microsoft.EntityFrameworkCore.SqlServer`
   - В) `Microsoft.AspNetCore.Authentication`
   - **Дұрыс жауап: А.** `IdentityDbContext<TUser>` Identity-дің Entity Framework Core кеңейтімінде орналасқан.
6. **Жаңа пайдаланушыға Student рөлін тағайындаудың дұрыс тәсілі қайсысы?**
   - А) `user.Role = "Student"`
   - Ә) `await userManager.AddToRoleAsync(user, "Student")`
   - Б) `await signInManager.AddRoleAsync(user, "Student")`
   - В) `[Authorize(Roles = "Student")]`
   - **Дұрыс жауап: Ә.** `UserManager` рөлді сервер жағында пайдаланушыға байланыстырады.
7. **Тек Admin рөліне рұқсат беретін жазылым қайсысы?**
   - А) `[Authorize(User = "Admin")]`
   - Ә) `[Authorize(Roles = "Admin")]`
   - Б) `[Role("Admin")]`
   - В) `[IdentityRole("Admin")]`
   - **Дұрыс жауап: Ә.** `Roles` параметрі әрекетті тек `Admin` рөліне шектейді.
8. **POST арқылы орындалатын Logout әрекетін CSRF шабуылынан қорғау үшін не қолданылады?**
   - А) `[ValidateAntiForgeryToken]`
   - Ә) `[AllowAnonymous]`
   - Б) `[FromQuery]`
   - В) `[ResponseCache]`
   - **Дұрыс жауап: А.** `[ValidateAntiForgeryToken]` POST сұрауының antiforgery токенін тексереді.
9. **Identity кестелерін жасағаннан кейін дерекқор схемасын жаңартатын команда қайсысы?**
   - А) `dotnet ef database update`
   - Ә) `dotnet identity create`
   - Б) `dotnet run migration`
   - В) `dotnet db sync`
   - **Дұрыс жауап: А.** `dotnet ef database update` бар миграцияларды дерекқорға қолданады.
10. **Student рөліндегі пайдаланушы Delete әрекетіне кіргенде күтілетін дұрыс нәтиже қандай?**
    - А) Жою автоматты түрде орындалады
    - Ә) Қолжетімділікке тыйым салынады
    - Б) Пайдаланушы Admin рөліне ауысады
    - В) Құпиясөз ашық түрде көрсетіледі
    - **Дұрыс жауап: Ә.** `[Authorize(Roles = "Admin")]` Student пайдаланушысының жою әрекетін бұғаттайды.

## Рефлексия

### 1. Неге рөлді жасырын өрістен қабылдауға болмайды?

Жасырын өріс браузерден келген кәдімгі HTTP дерегі, сондықтан пайдаланушы оны құралдар арқылы өзгерте алады. Егер сервер сол мәнге сенсе, шабуылдаушы өзін `Admin` деп белгілеп, рұқсатын көтеруі мүмкін. Бұл privilege escalation осалдығына әкеледі. Сондықтан тіркелу әрекеті `Student` рөлін сервер жағында ғана тағайындайды. Admin рөлі тек бастапқы seed конфигурациясы арқылы беріледі.

### 2. Delete батырмасын жасыру серверлік авторизацияны алмастыра ма?

Жоқ, батырманы жасыру интерфейсті ыңғайлы етеді, бірақ сұрауды қорғамайды. Пайдаланушы URL-ді тікелей шақыра алады немесе қолмен POST сұрауын жібере алады. Клиент жағындағы тексерулерді айналып өту оңай. Сондықтан жоюдың GET және POST әрекеттеріне `[Authorize(Roles = "Admin")]` серверлік атрибуты қойылған. POST-та бұған қоса antiforgery токені талап етіледі.

### 3. Тіркелу қатесін журналдан және ModelState-тен қалай тексердім?

Алдымен `ModelState.Values.SelectMany(e => e.Errors)` арқылы модель валидациясының қателерін жинап, `ValidationSummary` және өріс деңгейіндегі хабарламаларда көрсетемін. Identity пайдаланушыны құруда сәтсіз болса, `result.Errors` элементтерін `ModelState.AddModelError` арқылы формаға қосамын. Қайталанған email үшін қазақша түсінікті хабарлама беремін. `ILogger` валидация сәтсіздігін және Identity қате кодтарын жазады, бірақ құпиясөзді немесе формадағы пароль мәнін журналға шығармайды.

## Қорытынды және бағалау критерийлері бойынша өзін-өзі тексеру

Орындау кезінде ескерілген маңызды мәселе — авторизация cookie-сі тек `UseAuthentication()` middleware-і `UseAuthorization()`-тан бұрын орындалғанда ғана сұрауға қосылады; әйтпесе рөлді тексеру дұрыс жұмыс істемейді. Бұл жобада middleware реті `UseRouting()` → `UseAuthentication()` → `UseAuthorization()` деп бекітілген. Identity құпиясөзді хэшпен сақтайды, ал бастапқы Admin құпиялары User Secrets-тен оқылады.

- [x] 1. .NET 8 MVC құрылымы, SQLite және Identity package-тері бар.
- [x] 2. Қазақша тексеруі бар тіркелу, сервер беретін Student рөлі және қайталанған email қатесі бар.
- [x] 3. Кіру/шығу antiforgery-мен қорғалған; open redirect тексерілген.
- [x] 4. Students тізімі кірушілерге ашық, Create/Edit/Delete сервер жағында Admin-мен шектелген.
- [x] 5. Құпиялар репозиторийге жазылмайды; Identity құпиясөзді хэшпен сақтайды.
- [x] 6. Миграциялар репозиторийде бар және Identity кестелері SQLite-та тексерілген.
- [x] 7. Жеті сценарийге арналған нұсқаулар және төрт негізгі скриншот бар.
