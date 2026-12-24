# LAB 14 — مختبر أنظمة القدرة والآلات الكهربائية | Power Systems & Electrical Machines Lab

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · Developer: MURTAZA · المطور مرتضى / Developer Mortada

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي LTR) في ملف واحد `index.html` بلا مكتبات خارجية: حمل ثلاثي الطور وتصحيح معامل قدرة، محوّل، محرك حثي بنموذج كلوس، خط نقل مبسّط، تيار قصر عند القضبان، واستيراد نقاط تشغيل CSV — كلها محسوبة لحظياً من المدخلات مع حدود نموذج موثقة وبلا أي ادعاء قياسات حقيقية.

A bilingual (Arabic RTL / English LTR) interactive university lab in a single `index.html` with no external libraries: three-phase load with power-factor correction, transformer, Kloss-model induction motor, simplified transmission line, busbar short-circuit, and CSV operating-point import — all computed live from inputs, with documented model limits and no claim of real measurements.

## الروابط | Links

- المعاينة | Preview: https://murtaza-omr.github.io/lab-power-systems/
- المستودع | Repository: https://github.com/Murtaza-omr/lab-power-systems
- المنصة الموحدة للمختبرات | Unified Labs Platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- منصة المطور مرتضى | Mortada Platform: https://murtaza-omr.github.io/

## طريقة الاستخدام | How to use

### بالعربية

1. افتح `index.html` في المتصفح (أو رابط المعاينة). بدّل اللغة من زرّي العربية/English، أو استخدم `?lang=ar` و`?lang=en`.
2. لوحة التحكم في الصدارة تعرض 12 مؤشراً محسوباً حياً من مدخلات الوحدات الخمس.
3. **الحمل ثلاثي الطور:** عدّل V_LL وP ومعامل القدرة (متأخر/متقدم) والتوصيل Y/Δ والتردد والهدف، وراقب تيار الخط وبنك المكثفات Qc وسعة كل طور والمخطط الطوري الدوّار.
4. **المحوّل:** عدّل القدرة المقننة و%R و%X وكسر الحمل والفقدين، وراقب تنظيم الجهد الدقيق والكفاءة ومنحنى الكفاءة مقابل الحمل.
5. **المحرك الحثي:** عدّل الأقطاب والانزلاقات، وراقب منحنى عزم–انزلاق (كلوس) والوضع (محرك/توليد/كبح) وتحذير المنطقة غير المستقرة.
6. **خط النقل:** عدّل Vs وR وX والطول والحمل P/Q، وراقب جهد الاستقبال pu والخسائر وزاوية δ — أو إعلان انهيار الجهد إن لم يوجد حل.
7. **تيار القصر:** عدّل قدرة قصر المصدر و%Z والقاطع، وراقب Isc وهامش القاطع وحكمه.
8. **استيراد CSV:** الصق أو اختر ملفاً بأعمدة `name,P_kW,pf,V_LL` (ترويسة اختيارية، حد 500 صف) أو جرّب العيّنة الاصطناعية الموسومة، ثم صدّر النتائج CSV/JSON.
9. صدّر نتائج المختبر الحالية CSV/JSON من أزرار لوحة التحكم، واسأل صابونة AI (الكرة الحمراء) عن بيانات المختبر الحية.
10. راجع سجل الأحداث للتحذيرات والاستيراد والتصدير، وقسم النظرية للمعادلات والمراجع والحدود.

### In English

1. Open `index.html` in a browser (or the preview link). Switch language with the العربية/English buttons, or use `?lang=ar` / `?lang=en`.
2. The dashboard at the top shows 12 indicators computed live from the five module inputs.
3. **Three-phase load:** adjust V_LL, P, power factor (lag/lead), Y/Δ connection, frequency and target; watch line current, capacitor bank Qc, per-phase capacitance and the rotating phasor diagram.
4. **Transformer:** adjust rating, %R, %X, load fraction and losses; watch exact voltage regulation, efficiency and the efficiency-versus-load curve.
5. **Induction motor:** adjust poles and slips; watch the Kloss torque–slip curve, the mode (motoring/generating/braking) and the unstable-region warning.
6. **Transmission line:** adjust Vs, R, X, length and load P/Q; watch receiving voltage in pu, losses and angle δ — or a voltage-collapse announcement when no solution exists.
7. **Short circuit:** adjust source fault level, %Z and breaker; watch Isc, breaker margin and verdict.
8. **CSV import:** paste or choose a file with columns `name,P_kW,pf,V_LL` (optional header, 500-row limit) or try the labelled synthetic sample, then export results as CSV/JSON.
9. Export current lab results as CSV/JSON from the dashboard buttons, and ask Sabouna AI (the red ball) about live lab data.
10. Check the event log for warnings/imports/exports, and the theory section for equations, references and limits.

## المعادلات باختصار | Equations in brief

```text
Load:        S = P/pf · Q = P·tan(acos pf) (+ lag) · I_line = S·1000/(√3·V_LL)
             Qc = P·(tanθ1 − tanθ2) · C_Y = Qc·1000/(ω·V_LL²) · C_Δ = Qc·1000/(3ω·V_LL²)
Transformer: r = %R/100, x_ = %X/100 (reactance; underscore vs x = load fraction)
             a = x(r·cosθ ± x_·sinθ), b = x(x_·cosθ ∓ r·sinθ), VR = (√((1+a)²+b²)−1)·100%
             η = x·S·pf/(x·S·pf + Pi + x²·Pcu) · x_ηmax = √(Pi/Pcu)
Motor:       ns = 120f/poles · T/Tmax = 2/(s/smax + smax/s)  (Kloss approximation)
             T_r = (P_rated+P_fric)/ω_r,rated  ⇒  shaft Pout at s_r equals P_rated
             Pag = T_e·ωs · Pm = Pag(1−s) · Pcu2 = s·Pag
Line:        y=Vr_ph²: y² + (2A−Vs_ph²)y + (A²+B²) = 0, A=R·p+X·q, B=X·p−R·q (series R–X only)
Fault:       Z_src = S_base_kVA/(Ssc_MVA·1000) · Z_tot = Z_src + %Z/100 · Isc = I_rated2/Z_tot
```

## حدود النموذج | Model limits

- حمل متوازن جيبي مستقر فقط؛ لا توافقيات ولا عدم اتزان ولا عابرات. | Balanced sinusoidal steady state only; no harmonics, unbalance or transients.
- المحوّل: معاوقة سلسلة مكافئة، فقد حديد ثابت وفقد نحاس ∝ مربع الحمل؛ لا تشبع. تيار القصر الثانوي تقريب بمصدر صلب. | Transformer: equivalent series impedance, constant iron loss, load-squared copper loss; no saturation. Secondary Isc is a stiff-source approximation.
- المحرك: صيغة كلوس تقريب تعليمي موسوم؛ فقد الستاتور+الحديد ثابت كما يُدخل، وT_r=(P_rated+P_fric)/ω_r,rated حتى لا يُحسب الاحتكاك مرتين. مثال افتراضي (75 kW، s_r=0.03، احتكاك 0.8 kW، 4 أقطاب 50 Hz): T_r≈497.5 N·m وTmax≈1533.9 N·m وPout عند s_r تساوي 75 kW تماماً. | Motor: Kloss formula is a labelled teaching approximation; stator+iron loss is a constant as entered, and T_r=(P_rated+P_fric)/ω_r,rated so friction is not double-counted. Default example (75 kW, s_r=0.03, friction 0.8 kW, 4 poles 50 Hz): T_r≈497.5 N·m, Tmax≈1533.9 N·m, and Pout at s_r equals exactly 75 kW.
- خط النقل: R–X سلسلة فقط بلا سعة خط (لا نموذج π)؛ فوق ~100 km تصبح سعة الخط جوهرية خارج النموذج. كفاءة النقل عند P=0 وQ≠0 هي 0٪. | Line: series R–X only, no line capacitance (no π model); beyond ~100 km line capacitance is substantial and outside the model. Transmission efficiency at P=0, Q≠0 is 0%.
- تيار القصر: جمع مقادير تقريبي يتجاهل زاوية X/R ومساهمة المحركات، ويقلّل Isc عن الحل الطوري (غير متحفظ)؛ ليس دراسة حماية معتمدة. هامش قاطع صفر حدّي غير كافٍ عملياً. | Short-circuit: magnitude-sum approximation ignoring X/R angle and motor contribution, underestimating Isc versus the phasor solution (non-conservative); not a certified protection study. A zero breaker margin is marginal/practically inadequate.
- كل العيّنات الاصطناعية موسومة صراحة، ولا توجد قياسات حقيقية. | All synthetic samples are explicitly labelled; there are no real measurements.

المراجع | References: Grainger & Stevenson, *Power System Analysis*; Chapman, *Electric Machinery Fundamentals*; Fitzgerald, Kingsley & Umans, *Electric Machinery*. التفاصيل في `docs/SCIENTIFIC_REFERENCES.md`.

## الاعتماد والتواصل | Credit & contact

- المطور مرتضى / Developer Mortada — Developer: MURTAZA
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

## الترخيص | License

MIT — see [LICENSE](LICENSE).
