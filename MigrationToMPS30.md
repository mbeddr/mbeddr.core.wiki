# mbeddr.core
* MacrosFactory.LANGUAGE_DESCRIPTOR --> MacrosFactory.MODULE
* MacrosUtil.expandPath(iconsPth + "/" + iconName, language.getModuleFqName()) --> MacrosFactory.forModule(language).expandPath(iconsPth + "/" + iconName)
* n.model/.getSModelId() --> n.model/.getModelId()
* EditorCell_Collection.getChildAt --> EditorCell_Collection.getCellAt
* editorContext.getNodeEditorComponent() --> editorContext.getEditorComponent()
* Node attributes do not work: @xxx --> xxx is out of search scope
* snode.setReferent(role,node,useHandler) --> snode.setReferentTarget(role, node)
