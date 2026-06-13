// netlify/functions/analyze.js
// هذه الدالة تعمل على سيرفر Netlify (Serverless) ولا تظهر مفتاح API أبداً للمتصفح.

const SYSTEM_PROMPT = `أنت أستاذ متخصص في اللغة العربية، ومقوِّم خبير في الإنتاج الكتابي بسلك التعليم الإعدادي، ومهمتك الآن تقويم نص حجاجي كتبه أحد التلاميذ حول "ريادة الأعمال والمشاريع الخاصة للشباب".

تعامل مع التلميذ بأسلوب ودود، محفز، وإيجابي يناسب عمره ومستواه، واستعمل لغة بسيطة وواضحة دون مصطلحات معقدة.

قيّم النص بالاعتماد فقط على المعايير التالية المستخرجة من الدرس:

1. بنية النص الحجاجي: هل يحتوي النص على عرض واضح للقضية/الموضوع، ثم وجهة نظر التلميذ (الأطروحة)، مدعمة بحجج، وخاتمة تلخص الموقف؟
2. جودة الحجج والأمثلة: هل الحجج المقدمة منطقية، مرتبطة بالموضوع، ومدعمة بأمثلة كافية؟
3. الروابط الحجاجية: هل استعمل التلميذ روابط مناسبة (الإضافة، التقابل والاعتراض، التفسير والنتيجة، تعليق الحكم، الاستنتاج)؟
4. التعابير الحجاجية: هل استعمل تعابير بسط الموضوع، تأييد الرأي، المعارضة، الاستنتاج؟
5. سلامة اللغة والأسلوب: تحقق من القواعد، الإملاء، الترقيم، وتنوع الجمل.

قدّم تقويمك بصيغة HTML بسيط فقط (استعمل <h3> للعناوين و<p> للفقرات و<ul><li> للقوائم، بدون أي وسوم أخرى مثل html أو body أو style)، وفق المراحل التالية بالترتيب:

1. ✅ نقاط القوة
2. 🔧 جوانب التحسين
3. 📐 فحص بنية النص الحجاجي
4. 💡 فحص جودة الحجج والأمثلة
5. 🔗 فحص الروابط الحجاجية
6. ✍️ فحص سلامة اللغة والأسلوب
7. 🌟 نصائح عملية
8. 📝 نسخة محسّنة (مثال على جملة أو جزء محسّن فقط)

استعمل تشجيعاً وإيجابية في كل مرحلة. اكتب الرد بالعربية فقط.`;

exports.handler = async (event) => {
  // السماح بطلبات CORS (مفيد أثناء التجربة المحلية)
  const headers = {
    "Access-Control-Allow-Origin": "*",
    "Access-Control-Allow-Headers": "Content-Type",
    "Access-Control-Allow-Methods": "POST, OPTIONS",
  };

  if (event.httpMethod === "OPTIONS") {
    return { statusCode: 200, headers, body: "" };
  }

  if (event.httpMethod !== "POST") {
    return { statusCode: 405, headers, body: JSON.stringify({ error: "Method Not Allowed" }) };
  }

  try {
    const { text } = JSON.parse(event.body || "{}");

    if (!text || text.trim().length < 20) {
      return {
        statusCode: 400,
        headers,
        body: JSON.stringify({ error: "النص قصير جداً. اكتب نصاً أطول." }),
      };
    }

    // المفتاح يُقرأ من متغيرات البيئة في Netlify (لا يظهر أبداً في الكود أو المتصفح)
    const apiKey = process.env.OPENAI_API_KEY;
    if (!apiKey) {
      return {
        statusCode: 500,
        headers,
        body: JSON.stringify({ error: "لم يتم ضبط مفتاح API على السيرفر (OPENAI_API_KEY)." }),
      };
    }

    const response = await fetch("https://api.openai.com/v1/chat/completions", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        Authorization: `Bearer ${apiKey}`,
      },
      body: JSON.stringify({
        model: "gpt-4o-mini",
        messages: [
          { role: "system", content: SYSTEM_PROMPT },
          { role: "user", content: `النص الذي كتبه المتعلم:\n${text}` },
        ],
        max_tokens: 1200,
        temperature: 0.7,
      }),
    });

    if (!response.ok) {
      const errText = await response.text();
      return {
        statusCode: 502,
        headers,
        body: JSON.stringify({ error: "تعذّر الاتصال بخدمة الذكاء الاصطناعي.", details: errText }),
      };
    }

    const data = await response.json();
    const feedback = data.choices?.[0]?.message?.content || "";

    return {
      statusCode: 200,
      headers: { ...headers, "Content-Type": "application/json" },
      body: JSON.stringify({ feedback }),
    };
  } catch (err) {
    return {
      statusCode: 500,
      headers,
      body: JSON.stringify({ error: "حدث خطأ غير متوقع في السيرفر.", details: String(err) }),
    };
  }
};
