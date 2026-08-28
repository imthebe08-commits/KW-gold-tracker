# مراقب الذهب

تطبيق ويب عربي لمتابعة قيمة الذهب بالدينار الكويتي وحساب التغير منذ نقطة بداية محفوظة.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `artifacts/gold-watch/src/pages/home.tsx` — لوحة المتابعة وتجربة المستخدم.
- `artifacts/gold-watch/src/lib/gold-storage.ts` — حفظ الإعداد ونقطة البداية على الجهاز.
- `artifacts/api-server/src/services/gold-market.ts` — جلب أسعار الأعيرة والتحقق منها والتخزين المؤقت وإدارة المصدر الاحتياطي.
- `artifacts/api-server/src/routes/gold.ts` — تقديم سعر الذهب الموثق عبر عقد API.
- `lib/api-spec/openapi.yaml` — العقد المصدر لواجهة سعر الذهب.

## Architecture decisions

- المصدر الوحيد هو جدول أسعار الذهب الرسمي لوزارة التجارة والصناعة الكويتية. عند تعطل الموقع تُستخدم آخر قيمة رسمية محفوظة لمدة أقصاها 36 ساعة، ثم يفشل الطلب صراحة بدل عرض سعر تقديري كمصدر رسمي.
- البيانات الشخصية لا تحتاج تسجيل دخول في النسخة الأولى؛ إعداد الذهب ونقطة البداية محفوظان في localStorage على جهاز المستخدم.
- الحسابات تقديرية لسعر الذهب الفوري ولا تشمل المصنعية أو فرق سعر الشراء والبيع.

## Product

- اختيار الوزن بالغرام والعيار 24/22/21/18.
- عرض القيمة الحالية بالدينار الكويتي وسعر الغرام حسب العيار.
- حفظ نقطة بداية وحساب فرق القيمة ونسبة الزيادة أو النقصان.
- تحديث السعر تلقائياً كل خمس دقائق مع إمكانية التحديث اليدوي.
- نسخ رابط الصفحة لتضمينها داخل صفحة Notion.

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

_Populate as you build — sharp edges, "always run X before Y" rules._

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
