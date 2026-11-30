"""探測鉅亨網頁面結構：開啟頁面、截圖、列出可點擊的文字與 iframe。
結果會存在 debug/ 資料夾，用來決定正式截圖程式要點哪些按鈕。"""
import asyncio, json, os
from playwright.async_api import async_playwright

TARGETS = {
    "DXY": {"url": "https://invest.cnyes.com/index/GI/DXY", "click": None},
    # 這個網址是「歷史走勢」表格分頁，技術圖在「技術線圖」分頁，所以要再點一次
    "USDTWD": {"url": "https://invest.cnyes.com/forex/detail/USDTWD/history", "click": "技術線圖"},
}
OUT = "debug"
SELECTORS = "button, [role=tab], [role=button], [role=menuitem], a, li, span, div"


async def dump(page, name, tag):
    os.makedirs(OUT, exist_ok=True)
    await page.screenshot(path=f"{OUT}/{name}_{tag}.png", full_page=True)
    info = {"page_url": page.url, "frames": []}
    for i, fr in enumerate(page.frames):
        try:
            texts = await fr.eval_on_selector_all(
                SELECTORS,
                """els => els.filter(e => e.children.length <= 3)
                            .map(e => (e.innerText || e.getAttribute('title') || e.getAttribute('aria-label') || '').trim())
                            .filter(t => t && t.length <= 30)""",
            )
        except Exception as e:
            texts = [f"ERROR {e}"]
        info["frames"].append({"index": i, "url": fr.url, "texts": sorted(set(texts))[:300]})
        try:
            html = await fr.content()
            with open(f"{OUT}/{name}_{tag}_frame{i}.html", "w", encoding="utf-8") as f:
                f.write(html)
        except Exception:
            pass
    with open(f"{OUT}/{name}_{tag}.json", "w", encoding="utf-8") as f:
        json.dump(info, f, ensure_ascii=False, indent=2)
    print(name, tag, "frames:", [fr["url"] for fr in info["frames"]])


async def main():
    async with async_playwright() as p:
        browser = await p.chromium.launch()
        ctx = await browser.new_context(viewport={"width": 1400, "height": 1000},
                                        locale="zh-TW", timezone_id="Asia/Taipei")
        for name, t in TARGETS.items():
            page = await ctx.new_page()
            reqs = []
            page.on("response", lambda r, reqs=reqs: reqs.append(
                f"{r.status} {r.request.resource_type} {r.url}")
                if r.request.resource_type in ("xhr", "fetch", "websocket", "script", "document") else None)
            try:
                await page.goto(t["url"], wait_until="networkidle", timeout=60000)
            except Exception:
                print(name, "networkidle timeout, continue")
            await page.wait_for_timeout(6000)
            await dump(page, name, "1_loaded")
            if t["click"]:
                try:
                    await page.get_by_text(t["click"], exact=True).first.click(timeout=10000)
                    await page.wait_for_timeout(8000)
                    await dump(page, name, "2_after_click")
                except Exception as e:
                    print(name, "click failed:", e)
            os.makedirs(OUT, exist_ok=True)
            with open(f"{OUT}/{name}_network.txt", "w", encoding="utf-8") as f:
                f.write("\n".join(reqs))
        await browser.close()


asyncio.run(main())
