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
            model.IsAction = "0";
            PGHelper.GetIsAction(ref model);

            model.LabelMainPG = PGHelper.GetPG(model.LabelMainPGKey);
            model.LabelDetailPG = PGHelper.GetPG(model.LabelDetailPGKey);
            GetDetailImg(ref model);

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
                model.hfdivImg1_2 = GetDetailImgPath(pgKeyStr, isMobile);

                pgKeyStr = model.LabelDetailPGKey.Substring(1, 1);
                model.hfdivImg2_2 = GetDetailImgPath(pgKeyStr, isMobile);

                pgKeyStr = model.LabelDetailPGKey.Substring(2, 1);
                model.hfdivImg3_2 = GetDetailImgPath(pgKeyStr, isMobile);

                pgKeyStr = model.LabelDetailPGKey.Substring(3, 1);
                model.hfdivImg4_2 = GetDetailImgPath(pgKeyStr, isMobile);

                pgKeyStr = model.LabelDetailPGKey.Substring(4, 1);
                model.hfdivImg5_2 = GetDetailImgPath(pgKeyStr, isMobile);

                pgKeyStr = model.LabelDetailPGKey.Substring(5, 1);
                model.hfdivImg6_2 = GetDetailImgPath(pgKeyStr, isMobile);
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
