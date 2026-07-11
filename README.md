# Çatlı Ailesi

FiveM topluluk sitesi — roller, sohbet (HTTP), ticket, anket, hatıra, tarif.

## Kurulum

```bash
cd catli-ailesi
npm install
cp .env.example .env
npx prisma db push
npm run db:seed
npm run dev
```

Aç: [http://localhost:3000](http://localhost:3000)

### Sahip hesabı

| Alan | Değer |
|------|--------|
| E-posta | `sahip@catli.aile` |
| Şifre | `sahip123` (veya `.env` → `OWNER_PASSWORD`) |

## Komutlar

| Komut | Açıklama |
|--------|----------|
| `npm run dev` | Geliştirme sunucusu |
| `npm run build` | Production build |
| `npm run start` | Production sunucu |
| `npm run db:seed` | Sahip hesabını oluştur/güncelle |
| `npm run db:studio` | Prisma Studio |

## Özellikler

- E-posta/şifre auth, rol hiyerarşisi
- Metin sohbet (REST API, yenileme ile)
- Destek ticket, anket, hatıra, tarif
- Profil & tema ayarları
- Yönetim paneli (Yetkili+)
