# warsha-deploy — مشروع النشر من الكود للإنتاج

مشروع عملي بيجمع اللي اتعلمته في الكورس: تطبيق صغير، Docker، CI/CD، نشر، ومراقبة.

## المشروع بيعمل إيه

1. تطبيق صغير في ريبو، ومكتوب له Dockerfile نضيف.
2. خط CI على GitHub Actions: build ثم test ثم image.
3. Infrastructure مكتوبة كود بـ OpenTofu، والبيئة المحلية بتتشغل على Floci (محاكي AWS-compatible) من غير فاتورة.
4. النشر على Kubernetes بـ Helm، و GitOps بـ Argo CD.
5. مراقبة بـ Prometheus و Grafana.

## إزاي تشتغل عليه

```bash
git clone https://github.com/warshet-barmaga/warsha-deploy
cd warsha-deploy
docker compose up -d
```

الخطوات بالتفصيل في `docs/`، وكل خطوة مربوطة بالـ module بتاعها في [devops-roadmap](https://github.com/warshet-barmaga/devops-roadmap).

## لينكات

- القناة: https://www.youtube.com/@warshet_barmaga
- اللابات: https://killercoda.com/warshet-barmaga
