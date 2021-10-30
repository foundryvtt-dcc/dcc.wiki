You can use aliases in any roll on your sheet to reference attributes. To use an alias, type @alias in the text box for the roll. For example, to roll an attack roll, you can type +@ab+@str+1

This rolls your attack bonus, plus your strength, plus 1.

List of aliases:

        str: data.abilities.str.mod
        agi: data.abilities.agl.mod
        agl: data.abilities.agl.mod
        sta: data.abilities.sta.mod
        per: data.abilities.per.mod
        int: data.abilities.int.mod
        lck: data.abilities.lck.mod
        ref: data.saves.ref.value
        frt: data.saves.frt.value
        wil: data.saves.wil.value
        ac: data.attributes.ac.value
        check: data.attributes.ac.checkPenalty
        speed: data.attributes.speed.value
        hp: data.attributes.hp.value
        maxhp: data.attributes.hp.max
        level: data.details.level.value
        cl: data.details.level.value