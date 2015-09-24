using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using FL.Class;
using FL.Helper;

namespace FL.Fontend.Controllers
{
    public class PGController : Controller
    {
        #region Index

        public ActionResult Index(EightTextClass model)
        {
            return View(model);
        }

        [HttpPost]
        public ActionResult Index(EightTextClass model, int? page = 1)
        {
            #region Setting Now Time
            model.ddlYear = DateTime.Now.Year.ToString();
            string monthStr = DateTime.Now.Month.ToString();
            string dayStr = DateTime.Now.Day.ToString();
            string hourStr = DateTime.Now.Hour.ToString();
            string minuteStr = DateTime.Now.Minute.ToString();
            model.ddlMonth = monthStr.Length < 2 ? "0" + monthStr : monthStr;
            model.ddlDay = dayStr.Length < 2 ? "0" + dayStr : dayStr;
            model.ddlHour = hourStr.Length < 2 ? "0" + hourStr : hourStr;
            model.ddlMinute = minuteStr.Length < 2 ? "0" + minuteStr : minuteStr;
            #endregion

            #region Get Eight Text
            EightTextHelper.Get24Days(ref model);

            int iS = int.Parse(model.ddlYear);
            string tStr = model.ddlYear.Substring(model.ddlYear.Length - 1, 1);
            string color24Str = string.Empty;
            int num = int.Parse(model.ddlYear) % 12;
            model.LabelE1 = EightTextHelper.GetYearT(tStr);
            model.LabelE2 = EightTextHelper.GetYearD(num.ToString());
            model.LabelE4 = EightTextHelper.GetMonthD(model, ref color24Str);
            ViewBag.message = string.Format(@"<script type='text/javascript' language='javascript'>Run24Color({0});</script>", color24Str);
            model.LabelE3 = EightTextHelper.GetMonthT(model.LabelE1, model.LabelE4);

            if (model.LabelE4 == "丑" || (model.ddlMonth == "01" && model.LabelE4 == "子"))
            {
                int iS2 = iS - 1;
                tStr = iS2.ToString().Substring(iS2.ToString().Length - 1, 1);
                num = iS2 % 12;

                model.LabelE1 = EightTextHelper.GetYearT(tStr);
                model.LabelE2 = EightTextHelper.GetYearD(num.ToString());
                model.LabelE3 = EightTextHelper.GetMonthT(model.LabelE1, model.LabelE4);
            }

            string tDayStr = string.Empty, dDayStr = string.Empty, tenGodStr = string.Empty;
            EightTextHelper.GetDay(iS.ToString(), model.ddlMonth, model.ddlDay, ref tDayStr, ref dDayStr);
            model.LabelE5 = tDayStr;
            model.LabelE6 = dDayStr;
            model.LabelE8 = EightTextHelper.GetTimeD(iS.ToString(), model.ddlMonth, model.ddlDay, model.ddlHour, model.ddlMinute);
            model.LabelE7 = EightTextHelper.GetTimeT(model.LabelE5, model.LabelE8);

            if (model.hfIsAuto == "1")
            {
                ViewBag.message1 = @"<script type='text/javascript' language='javascript'>$('input[id^=\""" + "b" + "\"], #divYu, #divFirst, #divManual').hide();$('#divEightText, #b7, #divPG, #divAuto').show();</script>";
            }
            else
            {
                ViewBag.message1 = @"<script type='text/javascript' language='javascript'>$('#divYu, #divFirst, #divAuto, #yangBtn, #yangDuBtn, #yinBtn, #yinDuBtn').hide();$('#divEightText, #divPG, #divManual').show();$('#lblManual').text('');</script>";
            }

            #endregion

            #region 基本
            model.IsAction = "0";
            PGHelper.GetIsAction(ref model);
            model.PGWangXiang = PGHelper.GetWangXiang(model.LabelE4);
            model.PGYuePo = PGHelper.GetChong(model.LabelE4);
            model.PGRiChong = PGHelper.GetChong(model.LabelE6);
            PGHelper.GetKongWang(ref model);
            #endregion

            #region 本卦
            string PGPlate = string.Empty, PGPlate2 = string.Empty, PGPlateNum = string.Empty, PGPlateNum2 = string.Empty;
            model.LabelMainPG = PGHelper.GetPG(model.LabelMainPGKey, ref PGPlate, ref PGPlateNum);
            model.PGPlate = PGPlate;
            string mainNGStr = PGHelper.GetPGNG(model.LabelMainPGKey);
            model.LabelMainNG1 = mainNGStr.Substring(5, 1);
            model.LabelMainNG2 = mainNGStr.Substring(4, 1);
            model.LabelMainNG3 = mainNGStr.Substring(3, 1);
            model.LabelMainNG4 = mainNGStr.Substring(2, 1);
            model.LabelMainNG5 = mainNGStr.Substring(1, 1);
            model.LabelMainNG6 = mainNGStr.Substring(0, 1);
            PGHelper.GetShiYing(ref model, PGPlateNum);
            #endregion

            #region 化卦
            if (!string.IsNullOrEmpty(model.LabelDetailPGKey) && model.LabelMainPGKey != model.LabelDetailPGKey)
            {
                model.LabelDetailPG = PGHelper.GetPG(model.LabelDetailPGKey, ref PGPlate2, ref PGPlateNum2);
                string detailNGStr = PGHelper.GetPGNG(model.LabelDetailPGKey);
                model.LabelDetailNG1 = detailNGStr.Substring(5, 1);
                model.LabelDetailNG2 = detailNGStr.Substring(4, 1);
                model.LabelDetailNG3 = detailNGStr.Substring(3, 1);
                model.LabelDetailNG4 = detailNGStr.Substring(2, 1);
                model.LabelDetailNG5 = detailNGStr.Substring(1, 1);
                model.LabelDetailNG6 = detailNGStr.Substring(0, 1);
                GetDetailImg(ref model);
            }
            #endregion

            PGHelper.GetLiuQin(ref model);
            PGHelper.GetLiuShou(ref model);

            return Index(model);
        }

        #endregion

        #region Private function

        /// <summary>
        /// 取得化卦爻圖片
        /// </summary>
        /// <param name="model"></param>
        public void GetDetailImg(ref EightTextClass model)
        {
            if (!string.IsNullOrEmpty(model.LabelDetailPGKey))
            {
                string pgKeyStr = string.Empty;
                bool isMobile = (model.hfIsMobile == "1") ? true : false;

                pgKeyStr = model.LabelDetailPGKey.Substring(0, 1);
                model.hfdivImg6_2 = GetDetailImgPath(pgKeyStr, isMobile);

                pgKeyStr = model.LabelDetailPGKey.Substring(1, 1);
                model.hfdivImg5_2 = GetDetailImgPath(pgKeyStr, isMobile);

                pgKeyStr = model.LabelDetailPGKey.Substring(2, 1);
                model.hfdivImg4_2 = GetDetailImgPath(pgKeyStr, isMobile);

                pgKeyStr = model.LabelDetailPGKey.Substring(3, 1);
                model.hfdivImg3_2 = GetDetailImgPath(pgKeyStr, isMobile);

                pgKeyStr = model.LabelDetailPGKey.Substring(4, 1);
                model.hfdivImg2_2 = GetDetailImgPath(pgKeyStr, isMobile);

                pgKeyStr = model.LabelDetailPGKey.Substring(5, 1);
                model.hfdivImg1_2 = GetDetailImgPath(pgKeyStr, isMobile);
            }
        }

        /// <summary>
        /// 取得化卦爻圖片路徑
        /// </summary>
        /// <param name="pgKeyStr"></param>
        /// <param name="isMobile"></param>
        /// <returns></returns>
        public string GetDetailImgPath(string pgKeyStr, bool isMobile)
        {
            string result = string.Empty;

            if (pgKeyStr == "1")
            {
                if (isMobile)
                    result = Url.Content("~/Images/pgm1.jpg");
                else
                    result = Url.Content("~/Images/pg1.jpg");
            }
            else if (pgKeyStr == "3")
            {
                if (isMobile)
                    result = Url.Content("~/Images/pgm3.jpg");
                else
                    result = Url.Content("~/Images/pg3.jpg");
            }

            return result;
        }

        #endregion
    }
}
