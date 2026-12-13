# الجلسة الأولى (Week 01 — T-C-R-E-I)

## 1. التمرين الأول: تحسين وهيكلة كود الرواتب (`ex1_oop_salaries.py`)

### النسخة الضعيفة وملخص ردّها
- **الأمر الضعيف:** `oop` 
- **ملخص الرد:** أعطاني النموذج كوداً يعمل بنفس النتائج (`Ahmad 4500`, `Sarah 1600`, `Omar 4250`) واستخدم `ABC` والوراثة، لكنه أبقى دالة الطباعة داخل كلاس `Employee` ولم يرفق جدول مقارنة (قبل / بعد).

### النسخة المحسّنة (T-C-R-E-I) وملخص ردّها
- **الأمر المحسّن:**
  ```text
  أنت مهندس جودة أكواد (Code Quality Engineer) خبير في Python. أعد هيكلة كود الرواتب المرفق ليصبح تصميماً كائني التوجه (OOP) نظيفاً وقابلاً للتوسع.

  Context & Constraints:
  - يُستخدم الكود في نظام رواتب ويجب أن يلتزم بمبدأ المسؤولية الواحدة (Single Responsibility Principle).
  - استخدم صنفاً أساسياً مجرداً (Abstract Base Class عبر وحدة abc) يحدد دالة مجردة لحساب الراتب calculate_salary()، مع تطبيق الوراثة وPolymorphism لصنفَي FullTimeEmployee وPartTimeEmployee.
  - يجب أن تسمح البنية بإضافة نوع موظف جديد مستقبلاً بإنشاء صنف جديد يرث من الصنف الأساسي دون تعديل الكود القديم القائم.
  - حافظ على نفس المخرجات والنتائج الحسابية للبيانات الموجودة في الكود الأصلي (Ahmad: 4500، Sarah: 1600، Omar: 4250).

  References & Format:
  - الكود المرجعي: كود ex1_oop_salaries.py
  - قدّم الرد بالترتيب التالي فقط:
    1) الكود الكامل بعد الهيكلة مع تعليقات واضحة.
    2) جدول مقارنة Markdown (قبل / بعد) يوضح الفروقات من حيث البنية، قابلية التوسع، وقابلية الصيانة.
  ```
- **ملخص الرد الجديد:** قدّم كوداً نظيفاً يفصل حساب الراتب (`calculate_salary`) عن العرض في كلاس مستقل `PayrollReport`، وحافظ على النتائج `4500` و`1600` و`4250`، وأرفق جدول مقارنة واضحاً (قبل / بعد).

### الكود بعد الهيكلة والمخرجات
```python
from abc import ABC, abstractmethod


class Employee(ABC):
    def __init__(self, name: str, hours: int):
        self.name = name
        self.hours = hours

    @abstractmethod
    def calculate_salary(self) -> float:
        """كل نوع موظف يطبّق قاعدة حساب الراتب الخاصة به."""
        pass


class FullTimeEmployee(Employee):
    HOURLY_RATE = 25
    FIXED_BONUS = 500

    def calculate_salary(self) -> float:
        return self.hours * self.HOURLY_RATE + self.FIXED_BONUS


class PartTimeEmployee(Employee):
    HOURLY_RATE = 20

    def calculate_salary(self) -> float:
        return self.hours * self.HOURLY_RATE


class PayrollReport:
    def __init__(self, employees: list[Employee]):
        self.employees = employees

    def print_report(self) -> None:
        for emp in self.employees:
            print(emp.name, emp.calculate_salary())


if __name__ == "__main__":
    employees = [
        FullTimeEmployee("Ahmad", 160),
        PartTimeEmployee("Sarah", 80),
        FullTimeEmployee("Omar", 150),
    ]
    PayrollReport(employees).print_report()
```

**المخرجات:**
```text
Ahmad 4500
Sarah 1600
Omar 4250
```

### التقييم والتكرار (`Evaluate & Iterate`)
- **ما لاحظته:** الكود الثاني فصل المسؤوليات بشكل أوضح وأسهل للتوسع دون تعديل الكلاسات القديمة.
- **ما عدّلته / أضيفه:** في جولة تحسين قادمة سأضيف تحققاً لمنع الساعات أو الأجور السالبة.

### لماذا صار الأمر أفضل؟
لأنني حددت الدور والقيود المعمارية وترتيب الإخراج بوضوح بدل ترك النموذج يختار أسلوبه وحده.

---

## 2. التمرين الخامس: تحليل السجلات (`ex5_server.log`)

### النسخة الضعيفة وملخص ردّها
- **الأمر الضعيف:** `شو المشاكل بهاللوغ؟` 
- **ملخص الرد:** كتب تحليلاً نصياً عاماً يشمل رسائل `WARN` و`ERROR` معاً ولم يلتزم بإخراج JSON صالح فقط بدون نص إضافي.

### النسخة المحسّنة (T-C-R-E-I) وملخص ردّها
- **الأمر المحسّن:**
  ```text
  Role & Task:
  أنت مهندس موثوقية أنظمة (Site Reliability Engineer / Log Analyst). حلّل سجل الخادم المرفق واستخرج ملخصاً دقيقاً لأخطاء ERROR فقط.

  Context & Constraints:
  - السياق: سجل نظام متعدد الخدمات يضم خدمات مثل auth-service وpayment-api وdb-pool وcatalog-api.
  - استخرج الأسطر التي تحمل مستوى ERROR فقط، وتجاهل أي أسطر بمستوى آخر (مثل INFO أو WARN).
  - جمّع الأخطاء حسب الخدمة (service) ثم حسب نوع الخطأ (error_type)، واحسب العدد الدقيق (count) لكل مجموعة.
  - رتّب المجموعات من الأعلى إلى الأقل بناءً على الخطورة أولاً ثم التكرار ثانياً، وأضف لكل مجموعة فرضية سبب محتملة مختصرة (root_cause_hypothesis) مستندة إلى نص السجل.
  - قيد صارم للصيغة: أعد JSON صالحاً (Valid JSON) فقط، بدون أي نص قبله أو بعده.

  References:
  التزم ببنية JSON المحددة مع مصفوفة errors ومحتوى سجل ex5_server.log.
  ```
- **ملخص الرد الجديد:** أخرج كائن JSON صالحاً فقط، وجمّع أخطاء `ERROR` ورتّبها وكتب فرضيات سبب، لكنه كتب `count: 2` لـ `db-pool` في المحاولة الأولى قبل تصحيحه إلى `3`.

### النتيجة النهائية (JSON)
```json
{
  "errors": [
    {
      "service": "payment-api",
      "error_type": "Timeout while calling bank gateway (5000ms)",
      "severity": "high",
      "count": 3,
      "root_cause_hypothesis": "بطء أو انقطاع متقطع في الاتصال ببوابة البنك، إذ تجاوزت الطلبات 88121 و88125 و88133 مهلة 5000ms بينما نجح الطلب 88130 بينها؛ وقد يكون مرتبطاً بضغط على قاعدة البيانات في الفترة نفسها."
    },
    {
      "service": "db-pool",
      "error_type": "Too many connections (max=100)",
      "severity": "high",
      "count": 3,
      "root_cause_hypothesis": "استنفاد حد 100 اتصال في مجمّع الاتصالات بسبب تسرّب اتصالات أو استعلامات بطيئة تحجز الاتصالات أو ارتفاع مفاجئ في الحمل."
    },
    {
      "service": "catalog-api",
      "error_type": "NullPointerException in ProductMapper line 88",
      "severity": "medium",
      "count": 1,
      "root_cause_hypothesis": "قيمة null غير معالجة في ProductMapper عند السطر 88، غالباً بسبب بيانات منتج ناقصة أو غياب فحص null."
    },
    {
      "service": "auth-service",
      "error_type": "JWT signature invalid",
      "severity": "medium",
      "count": 1,
      "root_cause_hypothesis": "توكن JWT معدّل أو منتهي، أو اختلاف مفتاح التوقيع بين النسخ، أو محاولة تلاعب للمستخدم 3310."
    }
  ]
}
```

### التقييم والتكرار (`Evaluate & Iterate`)
- **ما لاحظته:** البنية والترتيب والفرضيات دقيقة، لكن عدد `db-pool` من نوع `ERROR` في السجل هو 3 وليس 2.
- **ما عدّلته:** طلبتُ تصحيح `count` لـ `db-pool` إلى 3 مع الحفاظ على JSON الصالح فقط، فعدّله النموذج مباشرة.

### لماذا صار الأمر أفضل؟
تحديد قيد JSON الصارم وشكل الحقول جعل الناتج منظماً وقابلاً للمعالجة برمجياً وسهل التدقيق.

---

## 3. مقارنة بين نموذجين على التمرين الخامس: Claude vs. Gemini (`ex5_server.log`)

- **الأمر المستخدم:** نفس الأمر المحسّن بإطار T-C-R-E-I لتحليل أخطاء `ERROR` فقط من `ex5_server.log` وإخراج JSON صالح فقط.
- **ملخص رد Claude:** التزم ببنية JSON والترتيب وكتب فرضيات تفصيلية مرتبطة بالسياق، لكنه في المحاولة الأولى كتب `count: 2` لـ `db-pool` ثم صحّحها إلى `3` بعد التنبيه.
- **ملخص رد Gemini:** التزم بنفس بنية JSON والترتيب، وأعطى الأعداد الصحيحة (`3`, `3`, `1`, `1`) من أول مرة مع فرضيات أقصر وأكثر مباشرة.

### التقييم والتكرار (`Evaluate & Iterate`)
- **ما لاحظته:** كلا النموذجين التزم باستخراج `ERROR` فقط وبصيغة JSON بدون نص خارجي؛ كلود كان أكثر تفصيلاً في الفرضيات بينما جيميناي كان أدق في العد الحرفي من أول مرة وأقصر في الشرح.
- **ما عدّلته / أضيفه:** مراجعة الأعداد يدوياً مقابل السجل، وتحديد مستوى التفصيل المطلوب بوضوح في الأمر.

### لماذا صار الأمر أفضل؟
اختبار نفس الأمر المحسّن على نموذجَين أظهر الفروقات العملية بينهما وجعل التقييم أكثر موضوعية.
