
# mbeddr.core
## core.base
### UtilButton
* MacrosFactory.LANGUAGE_DESCRIPTOR --> MacrosFactory.MODULE
* MacrosUtil.expandPath(iconsPth + "/" + iconName, language.getModuleFqName()) --> MacrosFactory.forModule(language).expandPath(iconsPth + "/" + iconName)
### IVisualizable
* n.model/.getSModelId() --> n.model/.getModelId()
### HorizLineCell
* EditorCell_Collection.getChildAt --> EditorCell_Collection.getCellAt


#general
* Node attributes do not work: @xxx --> xxx is out of search scope
* attributed concept link --> overwrite static getAttributed()