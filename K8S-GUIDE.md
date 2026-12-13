# دليل تنفيذ مشروع Docker + Kubernetes (Cloud Weather Pro)

> ملفات المشروع الأصلية لم تتغير. الإضافات فقط: مجلد `k8s/` وهذا الملف.

## الملفات المطلوب تسليمها
| المطلوب | المكان |
|---|---|
| Dockerfile (Frontend على nginx:stable-alpine) | `frontend/Dockerfile` |
| Dockerfile (Backend) | `backend/Dockerfile` |
| Deployment YAML (3 Replicas) | `k8s/frontend-deployment.yaml` (+ `k8s/backend-deployment.yaml`) |
| Docker Hub Link | `https://hub.docker.com/r/<USERNAME>/frontend` |
| GitHub Repo | ارفع كل المجلد |

## 1) بناء وتجربة الصور محليًا
```bash
cp .env.example .env   # لو الملف موجود، وإلا اعمل .env فيه POSTGRES_PASSWORD=...
docker compose up --build -d
# افتح http://localhost:8080
docker compose down
```

## 2) رفع الصور على Docker Hub
```bash
docker login
docker build -t <USERNAME>/backend:latest  ./backend
docker build -t <USERNAME>/frontend:latest ./frontend
docker push <USERNAME>/backend:latest
docker push <USERNAME>/frontend:latest
```
(أو ادفع الكود على GitHub فرع `main` وهيرفعهم الـ workflow الموجود، بعد إضافة Secrets: `DOCKER_USERNAME` و `DOCKER_PASSWORD`.)

## 3) تعديل اسم المستخدم في YAML
```bash
sed -i 's/YOUR_DOCKERHUB_USERNAME/<USERNAME>/g' k8s/backend-deployment.yaml k8s/frontend-deployment.yaml
```
وغيّر كلمة المرور في `k8s/secret.yaml`.

## 4) التشغيل على Kubernetes (minikube أو Docker Desktop)
```bash
minikube start            # أو فعّل Kubernetes من Docker Desktop
kubectl apply -f k8s/
# لو ظهر خطأ مؤقت في الـ pods لأن ConfigMap/Secret لسه ما اتعملتش، هيتصلح لوحده خلال ثواني
kubectl get pods          # لازم يظهر 3 pods للـ frontend و 3 للـ backend
kubectl get deployments
kubectl get svc
```
الوصول للتطبيق:
```bash
minikube service frontend --url     # minikube
# أو http://localhost:30080         # Docker Desktop
```

## اختبار الاتصال بين الخدمات
```bash
# Frontend -> Backend
kubectl exec deploy/frontend -- wget -qO- http://backend:5000/api/health
# Backend -> Database (لازم يظهر database: connected)
kubectl exec deploy/backend -- python -c "import urllib.request;print(urllib.request.urlopen('http://127.0.0.1:5000/api/health').read())"
# بعد البحث عن مدينة من المتصفح
kubectl exec deploy/db -- psql -U weatherapp -d weatherdb -c "select * from search_history;"
```

## أوامر مفيدة للمناقشة
```bash
kubectl describe deployment frontend
kubectl logs deploy/backend
kubectl scale deployment frontend --replicas=5
kubectl delete pod <pod-name>       # هيتعمل Pod جديد تلقائيًا
kubectl rollout restart deployment frontend
```

## شرح سريع للمناقشة
- **Dockerfile**: بياخد `nginx:stable-alpine`، وينسخ ملفات الواجهة و`nginx.conf`.
- **Deployment**: بيضمن إن عدد الـ Pods دايمًا 3 (`replicas: 3`) وبيعيد إنشاء أي Pod يقع.
- **Service**: بيدّي اسم DNS ثابت وبيوزّع الطلبات على الـ Pods. اسم Service الـ backend لازم يكون `backend` لأن `nginx.conf` بيعمل proxy إليه.
- **ConfigMap**: إعدادات عادية (اسم الداتابيز واليوزر والـ timeout).
- **Secret**: كلمة مرور قاعدة البيانات فقط (مشفرة base64، مش للإعدادات العادية).
- **PVC**: عشان بيانات Postgres متضيعش لو الـ Pod اتعمله restart.
