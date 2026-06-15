# python-fundamentals
My university python assignments


import pygame
import sys
import random
import array
import math

# ==========================================
# OYUN KURULUMU VE TEMEL AYARLAR
# ==========================================
pygame.init()
pygame.font.init()

# Cızırtıları önlemek için ses örnekleme kalitesini ve arabelleğini (buffer) optimize ediyoruz
try:
    pygame.mixer.pre_init(44100, -16, 2, 1024)
    pygame.mixer.init()
except Exception:
    print("Ses motoru başlatılamadı, oyun sessiz modda çalışacak.")

# Ekran Boyutları
EKRAN_GENISLIK = 800
EKRAN_YUKSEKLIK = 600
ekran = pygame.display.set_mode((EKRAN_GENISLIK, EKRAN_YUKSEKLIK))
pygame.display.set_caption("Dersten Kaçan Öğrenci")

# FPS ve Saat Ayarı
saat = pygame.time.Clock()
FPS = 60

# --- RENK PALETİ ---
BEYAZ = (255, 255, 255)
SIYAH = (15, 15, 15)
KOYU_PANEL = (30, 30, 40)
CANLI_KIRMIZI = (235, 77, 75)
BUTON_YESIL = (76, 209, 55)
YAZI_GRI = (220, 221, 225)
ALTIN_SARI = (251, 197, 49)

# Yazı Tipleri - Sistemde bulunmama ihtimaline karşı Arial yedekli yapıldı
def font_getir(isim, boyut, bold=False):
    try:
        return pygame.font.SysFont(isim, boyut, bold=bold)
    except Exception:
        return pygame.font.SysFont("Arial", boyut, bold=bold)

menu_baslik_font = font_getir("Trebuchet MS", 55, bold=True)
alt_baslik_font = font_getir("Arial", 24, bold=True)
skor_fontu = font_getir("Consolas", 28, bold=True)
buton_font = font_getir("Arial", 20, bold=True)

# Görselleri Yükleme ve %100 Çökme Koruması
try:
    arkaplan = pygame.image.load("assets/arkaplan.png").convert()
    arkaplan = pygame.transform.scale(arkaplan, (EKRAN_GENISLIK, EKRAN_YUKSEKLIK))
except Exception:
    arkaplan = pygame.Surface((EKRAN_GENISLIK, EKRAN_YUKSEKLIK))
    arkaplan.fill((128, 128, 128))

try:
    ogrenci_img = pygame.image.load("assets/ogrenci.png").convert_alpha()
    ogrenci_img = pygame.transform.scale(ogrenci_img, (80, 80))
except Exception:
    ogrenci_img = pygame.Surface((80, 80))
    ogrenci_img.fill((50, 150, 250))

# ==========================================
# 🛠️ PREMIUM & SIFIR CIZIRTI SOFT SES MOTORU
# ==========================================
def pruzsuz_ses_verisi_olustur(frekans_fonksiyonu, sure, ses_seviyesi=12000):
    """Cızırtıları önleyen, yumuşak geçişli stereo ses verisi üretir"""
    try:
        ornek_orani = 44100
        toplam_ornek = int(ornek_orani * sure)
        veri = array.array('h', [0] * (toplam_ornek * 2))
        
        for i in range(toplam_ornek):
            t = i / ornek_orani
            frekans = frekans_fonksiyonu(t, sure)
            ham_dalga = math.sin(2 * math.pi * frekans * t)
            
            if t < 0.02:
                zarf = t / 0.02
            elif t > sure - 0.04:
                zarf = (sure - t) / 0.04
            else:
                zarf = 1.0
                
            genlik = int(ses_seviyesi * ham_dalga * zarf)
            veri[i*2] = genlik
            veri[i*2+1] = genlik
            
        return pygame.mixer.Sound(buffer=veri)
    except Exception:
        return None

# Frekans Şablonları
ziplama_sesi = pruzsuz_ses_verisi_olustur(lambda t, s: 180 + (t / s) * 160, 0.15, 14000)
yanma_sesi = pruzsuz_ses_verisi_olustur(lambda t, s: max(60, 220 - (t / s) * 140), 0.4, 16000)
arka_plan_ritmi = pruzsuz_ses_verisi_olustur(lambda t, s: [110.00, 110.00, 123.47, 130.81, 130.81, 98.00][int((t / s) * 6) % 6], 2.5, 4000)

# Güvenli ses oynatma yardımcı fonksiyonu
def ses_oynat(ses_objesi, loop=0):
    if ses_objesi:
        try:
            ses_objesi.play(loop)
        except Exception:
            pass

def ses_durdur(ses_objesi):
    if ses_objesi:
        try:
            ses_objesi.stop()
        except Exception:
            pass

# Engeller için görsel yükleme havuzu
engel_gorselleri = {}
engel_isimleri = ["yoklama", "kalem", "kitap", "defter"]
for isim in engel_isimleri:
    try:
        img = pygame.image.load(f"assets/{isim}.png").convert_alpha()
        if isim == "yoklama": img = pygame.transform.scale(img, (50, 70))
        elif isim == "kalem": img = pygame.transform.scale(img, (60, 20))
        elif isim == "kitap": img = pygame.transform.scale(img, (60, 50))
        elif isim == "defter": img = pygame.transform.scale(img, (50, 60))
        engel_gorselleri[isim] = img
    except Exception:
        engel_gorselleri[isim] = None

# ==========================================
# YARDIMCI PROSEDÜREL FONKSİYONLAR
# ==========================================

def metin_ciz_golgeli(metin, font, renk, x, y):
    golge = font.render(metin, True, (40, 40, 40))
    asil_yazi = font.render(metin, True, renk)
    ekran.blit(golge, (x + 2, y + 2))
    ekran.blit(asil_yazi, (x, y))


def yeni_engel_olustur(oyun_hizi):
    tur = random.choice(engel_isimleri)
    if tur == "yoklama": w, h, y_pos = 50, 70, 460
    elif tur == "kalem": w, h, y_pos = 60, 20, random.choice([400, 460])
    elif tur == "kitap": w, h, y_pos = 60, 50, 480
    elif tur == "defter": w, h, y_pos = 50, 60, 470
        
    rect = pygame.Rect(EKRAN_GENISLIK + random.randint(0, 150), y_pos, w, h)
    return {"tur": tur, "rect": rect, "hiz": oyun_hizi, "gecildi": False}


def detayli_esya_ciz(ekran, tur, rect):
    if tur == "yoklama":
        pygame.draw.rect(ekran, (245, 245, 245), rect, border_radius=4)
        pygame.draw.rect(ekran, CANLI_KIRMIZI, (rect.x, rect.y, rect.width, 15), border_top_left_radius=4, border_top_right_radius=4)
        for i in range(rect.y + 25, rect.y + rect.height - 5, 10):
            pygame.draw.line(ekran, (160, 160, 160), (rect.x + 8, i), (rect.x + rect.width - 8, i), 2)
    elif tur == "kalem":
        pygame.draw.rect(ekran, (241, 196, 15), (rect.x, rect.y, rect.width - 15, rect.height), border_radius=2)
        pygame.draw.rect(ekran, (231, 76, 60), (rect.x, rect.y, 10, rect.height), border_top_left_radius=2, border_bottom_left_radius=2)
        ucu_x = rect.x + rect.width - 15
        pygame.draw.polygon(ekran, (230, 126, 34), [(ucu_x, rect.y), (rect.x + rect.width, rect.y + rect.height//2), (ucu_x, rect.y + rect.height)])
        pygame.draw.polygon(ekran, (0, 0, 0), [(rect.x + rect.width - 6, rect.y + rect.height//2 - 3), (rect.x + rect.width, rect.y + rect.height//2), (rect.x + rect.width - 6, rect.y + rect.height//2 + 3)])
    elif tur == "kitap":
        pygame.draw.rect(ekran, (41, 128, 185), rect, border_radius=5)
        pygame.draw.rect(ekran, (250, 250, 250), (rect.x + 6, rect.y + 4, rect.width - 12, rect.height - 8), border_top_right_radius=4, border_bottom_right_radius=4)
        pygame.draw.line(ekran, (127, 140, 141), (rect.x + 15, rect.y + 15), (rect.x + rect.width - 15, rect.y + 15), 2)
        pygame.draw.line(ekran, (127, 140, 141), (rect.x + 15, rect.y + 25), (rect.x + rect.width - 20, rect.y + 25), 2)
    elif tur == "defter":
        pygame.draw.rect(ekran, (155, 89, 182), (rect.x + 6, rect.y, rect.width - 6, rect.height), border_radius=4)
        for i in range(rect.y + 6, rect.y + rect.height, 10):
            pygame.draw.circle(ekran, (189, 195, 199), (rect.x + 3, i), 3)
            pygame.draw.line(ekran, (40, 40, 40), (rect.x, i), (rect.x + 6, i), 2)


def ana_menu():
    menu_aktif = True
    ses_oynat(arka_plan_ritmi, -1)
    
    while menu_aktif:
        ekran.blit(arkaplan, (0, 0))
        karartma = pygame.Surface((EKRAN_GENISLIK, EKRAN_YUKSEKLIK), pygame.SRCALPHA)
        karartma.fill((10, 10, 15, 160)) 
        ekran.blit(karartma, (0, 0))
        
        pygame.draw.rect(ekran, KOYU_PANEL, (120, 80, 560, 440), border_radius=15)
        pygame.draw.rect(ekran, ALTIN_SARI, (120, 80, 560, 440), width=3, border_radius=15)
        
        metin_ciz_golgeli("DERSTEN KAÇIŞ", menu_baslik_font, ALTIN_SARI, 225, 110)
        metin_ciz_golgeli("--- OYUN KURALLARI ---", alt_baslik_font, BEYAZ, 260, 190)
        metin_ciz_golgeli("* Okul eşyalarından zıplayarak kaç (BOŞLUK tuşu).", buton_font, YAZI_GRI, 150, 240)
        metin_ciz_golgeli("* Kalemlere dikkat et, bazen havadan uçarak gelirler!", buton_font, YAZI_GRI, 150, 275)
        metin_ciz_golgeli("* Toplam 4 devamsızlık (can) hakkın var.", buton_font, YAZI_GRI, 150, 310)
        metin_ciz_golgeli("* Yakalanırsan sınıfta kalırsın, büte kalmak için 'R'ye bas.", buton_font, YAZI_GRI, 150, 345)
        
        fare_pos = pygame.mouse.get_pos()
        buton_rect = pygame.Rect(300, 420, 200, 50)
        
        if buton_rect.collidepoint(fare_pos):
            pygame.draw.rect(ekran, (106, 239, 85), buton_rect, border_radius=10)
        else:
            pygame.draw.rect(ekran, BUTON_YESIL, buton_rect, border_radius=10)
            
        btn_yazi = buton_font.render("OYUNU BAŞLAT", True, SIYAH)
        ekran.blit(btn_yazi, (330, 433))
        
        pygame.display.update()
        
        for olay in pygame.event.get():
            if olay.type == pygame.QUIT:
                pygame.quit()
                sys.exit()
            if olay.type == pygame.MOUSEBUTTONDOWN:
                if buton_rect.collidepoint(olay.pos):
                    menu_aktif = False
        saat.tick(FPS)


# ==========================================
# ANA OYUN FONKSİYONU VE DÖNGÜSÜ
# ==========================================

def ana_oyun():
    oyuncu_rect = pygame.Rect(100, 450, 80, 80)
    oyuncu_hiz_y = 0
    yercekimi = 0.8
    ziplama_gucu = -16
    yerde_mi = True
    
    engeller_listesi = []
    engel_zamanlayici = 0
    engel_sikligi = 85  
    oyun_hizi = 7
    skor = 0
    devamsizlik_hakki = 4  
    
    oyun_aktif = True
    calisiyor = True

    ses_durdur(arka_plan_ritmi)
    ses_oynat(arka_plan_ritmi, -1)

    while calisiyor:
        for olay in pygame.event.get():
            if olay.type == pygame.QUIT:
                pygame.quit()
                sys.exit()
            
            if olay.type == pygame.KEYDOWN:
                if olay.key == pygame.K_SPACE and oyun_aktif and yerde_mi:
                    oyuncu_hiz_y = ziplama_gucu
                    yerde_mi = False
                    ses_oynat(ziplama_sesi)
                
                if olay.key == pygame.K_r and not oyun_aktif:
                    ana_oyun()  
                    return

        if oyun_aktif:
            oyuncu_hiz_y += yercekimi
            oyuncu_rect.y += oyuncu_hiz_y
            if oyuncu_rect.y >= 450:
                oyuncu_rect.y = 450
                oyuncu_hiz_y = 0
                yerde_mi = True

            engel_zamanlayici += 1
            if engel_zamanlayici >= engel_sikligi:
                engeller_listesi.append(yeni_engel_olustur(oyun_hizi))
                engel_zamanlayici = 0
                if oyun_hizi < 16:
                    oyun_hizi += 0.25

            for engel in engeller_listesi[:]:
                indigo = engel["rect"]
                indigo.x -= engel["hiz"]
                
                if indigo.x < -80:
                    engeller_listesi.remove(engel)
                elif indigo.x + indigo.width < oyuncu_rect.x and not engel["gecildi"]:
                    engel["gecildi"] = True
                    skor += 1

                if oyuncu_rect.colliderect(indigo):
                    devamsizlik_hakki -= 1  
                    engeller_listesi.remove(engel)  
                    if devamsizlik_hakki <= 0:
                        oyun_aktif = False
                        ses_durdur(arka_plan_ritmi)  
                        ses_oynat(yanma_sesi)       

        # Çizim Dünyası
        ekran.blit(arkaplan, (0, 0))
        
        if oyun_aktif:
            ekran.blit(ogrenci_img, (oyuncu_rect.x, oyuncu_rect.y))
            
            for engel in engeller_listesi:
                gorsel = engel_gorselleri[engel["tur"]]
                if gorsel:
                    ekran.blit(gorsel, (engel["rect"].x, engel["rect"].y))
                else:
                    detayli_esya_ciz(ekran, engel["tur"], engel["rect"])
            
            pygame.draw.rect(ekran, KOYU_PANEL, (15, 15, 340, 45), border_radius=8)
            pygame.draw.rect(ekran, ALTIN_SARI, (15, 15, 340, 45), width=2, border_radius=8)
            
            skor_yazisi = skor_fontu.render(f"SKOR: {skor}  CAN: {devamsizlik_hakki}", True, BEYAZ)
            ekran.blit(skor_yazisi, (30, 23))
        else:
            paneli_kapa = pygame.Surface((EKRAN_GENISLIK, EKRAN_YUKSEKLIK), pygame.SRCALPHA)
            paneli_kapa.fill((10, 10, 15, 200))
            ekran.blit(paneli_kapa, (0, 0))
            
            pygame.draw.rect(ekran, KOYU_PANEL, (180, 140, 440, 320), border_radius=15)
            pygame.draw.rect(ekran, CANLI_KIRMIZI, (180, 140, 440, 320), width=2, border_radius=15)
            
            metin_ciz_golgeli("KALDINIZ!", menu_baslik_font, CANLI_KIRMIZI, 275, 170)
            metin_ciz_golgeli("Devamsızlıktan Sınıfta Kaldın.", alt_baslik_font, YAZI_GRI, 240, 240)
            metin_ciz_golgeli(f"Toplam Skorun: {skor}", alt_baslik_font, BEYAZ, 310, 290)
            metin_ciz_golgeli("Büte Kalmak İçin 'R' Tuşuna Bas", alt_baslik_font, BUTON_YESIL, 225, 360)

        pygame.display.update()
        saat.tick(FPS)

if __name__ == "__main__":
    ana_menu()
    ana_oyun()