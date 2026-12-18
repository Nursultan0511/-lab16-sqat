# Лаб 16 — Эцсийн нэгтгэсэн даалгавар

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

Кино театрын тасалбарын үнийн логик (TicketPricing) — спецификацитай,
гэхдээ хэрэгжүүлэлтэд ХЭД ХЭДЭН алдаа нуугдсан.

## Урсгал

1. **Тест дизайн** — `test-design.md`-д EP/BVA хүснэгт бөглөх
2. **Репо + CI** — branch protection, гурван хаалгатай `mvn -B verify`
3. **PR #1** — спецификациас тестүүд бичих → улаан → алдаа баримтжуулж засах → ногоон
4. **PR #2** — PIT mutation score хэмжиж сайжруулах
5. **Review** — `review-checklist.md`-ээр

## Командууд

```bash
mvn verify                                     # 3 хаалга: checkstyle + тест + хамралт(80%)
mvn test-compile org.pitest:pitest-maven:mutationCoverage   # тайлан: target/pit-reports/index.html (test-compile-гүй бол «No mutations found»)
```

Дэлгэрэнгүйг лабораторийн удирдамжаас харна уу.

## Локал шалгалтын үр дүн

`results/` хавтас дахь текст лог болон JaCoCo CSV нь шалгалтын эхлэл болон зассан хувилбарын нотолгоо болно.

| Үе шат | Тест | Хамралт | Үр дүн |
|--------|------|---------|--------|
| Эхлэл (`mvn-verify-start.txt`, `jacoco-start.csv`) | 8 амжилттай | Мөр 18/18 (100%) | `BUILD SUCCESS` |
| Заагийн тест, засвараас өмнө (`mvn-test-red.txt`) | 25, 4 унасан | — | 5/6, 64/65 насны зааг болон weekend нэмэгдлийг илрүүлсэн |
| Зассан (`mvn-verify-fixed.txt`, `jacoco-fixed.csv`) | 25 амжилттай | Мөр 18/18 (100%); салбар 16/16 (100%) | `BUILD SUCCESS` |

PIT-ийн эхний болон зассан хувилбарын оролдлогын лог (`pit-start.txt`, `pit-fixed.txt`) `BUILD FAILURE` гэж төгссөн. PIT plugin-ийг татах үед Maven local repository болох `/home/nursultan/.m2/repository` бичих боломжгүй байсан тул мутацийн тоо, score гараагүй. Энэ нь PIT амжилттай ажилласан гэсэн нотолгоо биш.
