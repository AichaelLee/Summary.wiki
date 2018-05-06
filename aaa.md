SELECT
    得意先マスタ.得意先コード "id"
    , regexp_replace(
      trim(得意先マスタ.得意先名１)
      , '☆|◎|∞|○|^OGM |^F|^PGM |^PGM　|^\$F UL |^\$\s*F|^RT |^UL |\$|◆|●|∞|§|☆|★|^\$|^/.*★|^/.*ゆ|^/.*￡'
      , ''
      , 'g'
    ) "得意先名１"

     FROM
    得意先マスタ
WHERE
得意先コード = /*customersCd*/:customersCd