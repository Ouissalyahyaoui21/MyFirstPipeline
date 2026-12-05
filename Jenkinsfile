pipeline {
    agent any
    stages {
        stage('Hello') {
            steps {
                echo 'Hello World'
            }
        }
        stage('Build') {
            steps {
                echo 'Dev'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Mise en production'
            }
        }
    }
}
```[cite: 24, 27, 29, 30]

<Steps>
  <Step subtitle="GitHub • 1 دقيقة" title="إنشاء ملف Jenkinsfile داخل المستودع">
    ادخلي إلى المستودع الذي أنشأتِهِ على GitHub (مثلاً `MyFirstPipeline`)، ثم اضغطي على **Add file** ← **Create new file**[cite: 29].
    *Verification:* يفتح محرر ملفات جديد يطلب منكِ كتابة اسم الملف في الأعلى[cite: 29].
  </Step>

  <Step subtitle="GitHub • 1 دقيقة" title="تسمية الملف ولصق محتوى Pipeline">
    في خانة اسم الملف اكتبي `Jenkinsfile` تماماً، وفي مساحة الكتابة الكبيرة الصقي كود الـ `pipeline` بالمراحل الأربع (`Hello` و `Build` و `Test` و `Deploy`)[cite: 27, 29, 30].
    *Verification:* يظهر اسم الملف `Jenkinsfile` في الأعلى والكود مكتوب داخل المحرر[cite: 29].
  </Step>

  <Step subtitle="GitHub • 1 دقيقة" title="حفظ الملف عبر Commit changes">
    انزلي إلى أسفل الصفحة واضغطي على زر **Commit changes...** ثم أكّدي بالضغط على **Commit changes** في النافذة الصغيرة[cite: 29, 30].
    *Verification:* ترجعين إلى صفحة المستودع وتجدين ملف `Jenkinsfile` ظاهراً ضمن ملفات المشروع[cite: 29].
  </Step>
</Steps>

<ElicitationsGroup message="إذا احتجتِ توضيحاً إضافياً في هذه الخطوة:">
  <Elicitation label="ما معنى Commit changes؟" query="ما معنى Commit changes في GitHub وماذا يحدث بعد الضغط عليها؟"/>
  <Elicitation label="كيف أربطه بـ Jenkins؟" query="أنشأت ملف Jenkinsfile على GitHub، كيف أربطه بمهمة PipelineGitHub في Jenkins؟"/>
  <Elicitation label="خطأ في صياغة Jenkinsfile" query="عند تشغيل Jenkins ظهر خطأ في قراءة Jenkinsfile، كيف أتحقق من صياغته؟"/>
</ElicitationsGroup>
