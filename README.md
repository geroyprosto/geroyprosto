# Sümeyra Adsız

I build software for students. In my [C# vocabulary quiz](https://github.com/geroyprosto/winforms-quiz), the alphabet decides which question comes next. In [**YKSim**](https://github.com/geroyprosto/yks_tracker), the next step depends on the student.

## YKSim · Study planner

**“I have 30 minutes. What should I study?”** That’s the question behind YKSim, my study planner for Türkiye’s university entrance exam. In this demo, YKSim suggests that a student spend those 30 minutes reviewing mistakes from a Turkish practice test.

[Product overview](https://yks-tracker-puce.vercel.app/about) · [Source code](https://github.com/geroyprosto/yks_tracker) · [Run the demo locally](https://github.com/geroyprosto/yks_tracker#yerelde-çalıştır)

<p align="center">
  <a href="https://github.com/geroyprosto/yks_tracker"><img src="assets/yksim.jpg" width="520" alt="YKSim suggests spending 30 minutes reviewing incorrect answers from the Turkish section of a practice exam."></a>
</p>

### How it works

- The [planner](https://github.com/geroyprosto/yks_tracker/blob/main/src/lib/coach-plan.ts) fits unfinished tasks into the time available. [Planning tests](https://github.com/geroyprosto/yks_tracker/blob/main/tests/coach-plan.test.ts)
- The [timer](https://github.com/geroyprosto/yks_tracker/blob/main/src/lib/timing.ts) splits a 23:50–00:10 session into ten minutes on each day. [Timer tests](https://github.com/geroyprosto/yks_tracker/blob/main/tests/timing.test.ts)

<details>
<summary>Türkçe</summary>

Öğrenciler için yazılım geliştiriyorum. C# ile yazdığım [Almanca kelime oyununda](https://github.com/geroyprosto/winforms-quiz) sıradaki soruyu harf sırası belirliyor. [YKSim](https://github.com/geroyprosto/yks_tracker) ise öğrencinin görevlerine, deneme sonuçlarına ve ayırabildiği süreye göre bir sonraki çalışmayı öneriyor.

Yukarıdaki örnekte öğrencinin yarım saati var. YKSim, bu süreyi TYT Türkçe denemesinde yanlış yaptığı sorulara ayırmasını öneriyor.

[Uygulamayı tanı](https://yks-tracker-puce.vercel.app/about) · [Mimariyi incele](https://github.com/geroyprosto/yks_tracker/blob/main/docs/ARCHITECTURE.md) · [Demoyu çalıştır](https://github.com/geroyprosto/yks_tracker#yerelde-çalıştır)

</details>
