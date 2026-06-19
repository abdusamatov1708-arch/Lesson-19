# Lesson-19
import time
from dataclasses import dataclass, field
from collections import Counter
from typing import List, Dict, Any


def timed(func):
    def wrapper(*args, **kwargs):
        boshlanish = time.perf_counter()
        natija = func(*args, **kwargs)
        tugash = time.perf_counter()
        print(f"⏱️ [{func.__name__}] funksiyasi {tugash - boshlanish:.6f} soniya vaqt oldi.")
        return natija

    return wrapper


@dataclass
class LogYozuv:
    sana: str
    level: str
    xabar: str
    user_id: int
    meta: Dict[str, Any] = field(default_factory=dict)


@timed
def filterlash(yozuvlar: List[LogYozuv], **filtrlar) -> List[LogYozuv]:
    filtrlar_yozuvlar = []
    for yozuv in yozuvlar:
        mos_keladi = True
        for kalit, qiymat in filtrlar.items():
            if hasattr(yozuv, kalit):
                if getattr(yozuv, kalit) != qiymat:
                    mos_keladi = False
                    break
            elif kalit in yozuv.meta:
                if yozuv.meta[kalit] != qiymat:
                    mos_keladi = False
                    break
            else:
                mos_keladi = False
                break
        if mos_keladi:
            filtrlar_yozuvlar.append(yozuv)
    return filtrlar_yozuvlar


@timed
def tahlil_va_dashboard(yozuvlar: List[LogYozuv]):
    if not yozuvlar:
        print("Tahlil qilish uchun loglar mavjud emas.")
        return

    level_sanagich = Counter(log.level for log in yozuvlar)

    kunlik_sanagich = Counter(log.sana for log in yozuvlar)

    top_xabarlar = Counter(log.xabar for log in yozuvlar).most_common(3)

    print("\n" + "=" * 50)
    print("📊 SERVER LOG TAHLILI DASHBOARDI")
    print("=" * 50)

    print(f"📋 Jami loglar soni: {len(yozuvlar)} ta\n")

    print("🔍 LOG LEVEL STATISTIKASI:")
    for lvl, soni in level_sanagich.items():
        belgi = "ℹ️" if lvl == "INFO" else "⚠️" if lvl == "WARNING" else "🚨"
        print(f"  {belgi} {lvl}: {soni} ta")

    print("\n📅 KUNLIK AGREGATSIYA (LOGLAR SONI):")
    for sana, soni in sorted(kunlik_sanagich.items()):
        print(f"  📅 {sana}: {soni} ta log")

    print("\n🔝 ENG KO'P UCHRAGAN TOP 3 XABAR:")
    for i, (xabar, soni) in enumerate(top_xabarlar, 1):
        print(f"  {i}. \"{xabar}\" — {soni} marta")
    print("=" * 50 + "\n")


if __name__ == "__main__":
    loglar = [
        LogYozuv("2026-06-19", "INFO", "User logged in", 101, {"ip": "192.168.2.11"}),
        LogYozuv("2026-06-19", "WARNING", "High CPU usage", 0, {"cpu": "85%"}),
        LogYozuv("2026-06-19", "ERROR", "Database connection failed", 102),
        LogYozuv("2026-06-19", "INFO", "User logged in", 103, {"ip": "192.168.2.5"}),
        LogYozuv("2026-06-20", "ERROR", "Database connection failed", 101),
        LogYozuv("2026-06-20", "INFO", "File uploaded successfully", 104),
        LogYozuv("2026-06-20", "INFO", "User logged in", 105),
    ]

    tahlil_va_dashboard(loglar)

    print("🔍 ERROR leveli bo'yicha filterlash natijasi:")
    error_loglar = filterlash(loglar, level="ERROR")
    for log in error_loglar:
        print(f"  -> {log.sana} | {log.level} | {log.xabar} (User ID: {log.user_id})")

    print("\n🔍 Meta ichidagi IP bo'yicha filterlash natijasi:")
    ip_loglar = filterlash(loglar, ip="192.168.1.1")
    for log in ip_loglar:
        print(f"  -> {log.sana} | {log.level} | {log.meta}")
