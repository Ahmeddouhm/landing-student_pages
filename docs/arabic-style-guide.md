# CodeBac Egyptian Arabic & Bilingual Terminology Guide

This guide standardizes Arabic copy and typography across all CodeBac portals (`Landing`, `Student`, `Parent`, `Reviewer`, and `Admin`).

## 1. Tone & Register
- Write interface prose, instructions, empty states, confirmations, and feedback messages in **natural, respectful Egyptian Arabic** rather than stiff Modern Standard Arabic (MSA).
- Keep sentences concise, direct, and encouraging.

### Phrase Substitutions
| Avoid (Stiff MSA) | Prefer (Natural Egyptian Arabic) |
|---|---|
| `لا يوجد / لا توجد` | `مفيش` |
| `لم يتم ... بعد` | `لسه مفيش ...` / `لسه ما اتسلمش ...` |
| `يُستخدم مرة واحدة` | `بيتستخدم مرة واحدة` |
| `يرجى إدخال / برجاء` | `اكتب` / `اختار` |
| `تم إيقاف / تمت إزالة` | `اتوقف` / `اتشال` / `اتحفظ` (or short action labels) |
| `هذا الحقل مطلوب` | `الخانة دي مطلوبة.` |
| `البحث الثنائي / الاستدعاء الذاتي` | `Binary Search` / `Recursion` |

## 2. Bilingual Technical Terms Policy
Keep established Computer Science, platform, and workflow technical terms **in English** inside Arabic sentences:
- **Assessments & Gamification:** `Quiz`, `Quizzes`, `Mock Exam`, `Mock Exams`, `Streak`, `Leaderboard`, `XP`
- **Roles & Portals:** `Admin`, `Reviewer`, `Dashboard`, `Audit Log`
- **Curriculum & Engineering:** `Python`, `SQL`, `HTML`, `CSS`, `JS`, `Markdown`, `JSON`, `API`, `Test Cases`, `AI`, `AI Tutor`, `RAG`, `Revision #N`
- **Keep in Arabic:** `الطالب / الطلبة`, `ولي الأمر`, `حسابي`, `الدروس`, `الوحدات`, `المواد`, `المحتوى`, `المجتمع`, `القاموس`

## 3. RTL & Arabic Typography Rules
1. **Never** apply `font-mono`, `uppercase`, or positive letter-spacing (`tracking-wide`, `tracking-wider`, `tracking-widest`) to elements that render Arabic words—positive letter-spacing breaks Arabic cursive ligatures.
2. **Do** apply `font-mono` with `dir="ltr"` to numbers, percentages, fractions (`18 / 20`), timestamps, code snippets, IDs, linking codes (`CB-2222-EG`), and raw enum codes.
3. Wrap prose user/content previews in `dir="auto"` when text may start with either Arabic or English.

