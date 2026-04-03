## Easy Import DAZ ##

The Import DAZ tool is a general tool for importing DAZ Studio scenes, but almost always we must perform several more steps before the characters are ready to be posed. It may be difficult to know exactly which tools to use and in what order. The Easy Import DAZ tool is intended to solve these problems. It is further discussed in the blog posts [Easy Import](Import_Import_https:__diffeomorphic.blogspot.com_2021_03_easy-import.html) and  [Favorite morphs and easy import](https://diffeomorphic.blogspot.com/2021/05/morph-presets-and-easy-import.html).

![easy.png](images/2755556049-easy.png)

A file selector opens where we select the duf file that we saved in DAZ Studio. The options allow us to select how the character is imported and which tools are applied to after it has been imported.

* [Mesh Fitting](Import_Import_Mesh_Fitting): Method used for fitting meshes to morphs. This is the same option as the [Import DAZ](Import%20DAZ) tool.
    * Unmorphed Shared (Environments)
    * Unmorphed Unique (Environments)
    * Morphed (Characters)
    * DBZ File (Characters)
* Material Method: This is the same option as the [Import DAZ](Import_Import_Import_DAZ) tool.
    * BSDF (Cycles Only)
    * Extended Principled 
    * Single Principled 
* [Viewport Color](Import_Import_Viewport_Color): The viewport colors assigned to materials. Since the viewport color never appears in renders, this only affects the viewport appearance, not rendered images. Method used for fitting meshes to morphs. This is the same option as the [Import DAZ](https://bitbucket.org/Diffeomorphic/import_daz/wiki/Import/Import%20DAZ) tool.
    * Skin
    * Clothes
* [Apply Transforms](Import_Import_.._Setup_Corrections_Apply_Transforms): pply transforms to selected objects and its children.
* [Merge Materials](Import_Import_.._Setup_Materials_Merge_Materials): Merge identical materials.
* [Eliminate Empties](Import_Import_.._Setup_Corrections_Eliminate_Empties): Delete non-hidden empties, parenting its children to its parent instead.
* [Merge Rigs](Import_Import_.._Setup_Corrections_Merge_Rigs): Merge all rigs to the main character rig.
    * Duplicate Distance (cm): Create separate bones if several bones with the same name are found,\nand they are at least this far apart (in centimeters).
    * Create Duplicate Bones: Create separate bones if several bones with the same name are found.
    * Non-conforming Rigs: Also merge non-conforming rigs. (Bone parented and with no bones in common with main rig).
        * Never: Don't merge non-conforming bones.
        * Widget Controls: Only merge known widget controls.
        * Children: Merge non-conforming bones of child rigs.
        * All Rigs: Merge all non-conforming bones, even it they belong to separate figures.
    * Convert To Widgets: Convert widget mesh to bone custom shapes.
    * Tie Rigs Instead: Drive bone in child rigs with copy transforms constraints.
* [Merge Toes](Import_Import_.._Setup_Corrections_Merge_Toes): Merge separate toes into a single toe bone.
* [Use Favorite Morphs](Import_Import_.._Setup_Morphs_Load_Favorite_Morphs): Load a favorite morphs instead of loading standard morphs.
* Favorite Morphs: Path to favorite morphs. Only visible if Use Favorite Morphs is enabled.
* [Head](Import_Import_.._Setup_Morphs_Import_Head): Import all head morphs. Only visible if the global "Face Morph Subpanels" setting is enabled.
* [Units](Import_Import_.._Setup_Morphs_Import_Units): Import all face units, i.e. head morphs except visemes. Only visible if the global "Face Morph Subpanels" setting is disabled.
* [Visemes](Import_Import_.._Setup_Morphs_Import_Visemes): Import all visemes. Only visible if the global "Face Morph Subpanels" setting is disabled.
* [Expressions](Import_Import_.._Setup_Morphs_Import_Expressions): Import all expressions.
* [FACS](Import_Import_.._Setup_Morphs_Import_FACS): Import all FACS units.
* [FACS Details](Import_Import_.._Setup_Morphs_Import_FACS_Details): Import all FACS details.
* [FACS Expressions](Import_Import_.._Setup_Morphs_Import_FACS_Expressions): Import all FACS expressions.
* [Anime](Import_Import_.._Setup_Morphs_Import_Anime_Morphs): Import all anime units.
* [FACS](Import_Import_.._Setup_Morphs_Import_Powerpose): Import all powerpose units.
* [Body](Import_Import_.._Setup_Morphs_Import_Body_Morphs): Import all body morphs.
* [Bulges](Import_Import_.._Setup_Morphs_Import_Bulges): Import all bulges morphs for Genesis and Genesis 2.
* [JCMs](Import_Import_.._Setup_Morphs_Import_JCMs): Import all JCMs (Joint Corrective Morphs).
* [Masculine](Import_Import_.._Setup_Morphs_Import_Masculine_Morphs): Import all Genesis 9 masculine morphs.
* [Feminine](Import_Import_.._Setup_Morphs_Import_Masculine_Feminine): Import all Genesis 9 feminine morphs.
* [Flexions](Import_Import_.._Setup_Morphs_Import_Flexions): Import all flexions.
* [Baked Correctives](Import_Import_.._Setup_Morphs_Import_Baked_Correctives): Import all custom correctives for baked morphs.
* [DAZ Favorites](Import_Import_.._Setup_Morphs_Import_DAZ_Favorites): Import DAZ favorite morphs.
* Use Adjusters: Add an adjuster for the morph type. Dependence on FBM and FHM morphs is ignored. Useful if the character is baked.
* Use Suffix: Use morph suffixes.
    * None: Don't add morph suffixes.
    * Smart: Add suffixes to duplicate meshes,i.e. if the rig has several meshes with the same topology".
    * Geografts_ Add suffixes to geograft morphs based on the geograft name.
    * Add custom morph suffixes to all morphs.
* [Transfer To Face Meshes](Import_Import_.._Setup_Morphs_Transfer_Shapekeys): Automatically transfer shapekeys to face meshes like eyelashes, tears, brows and beards. Can be disabled if face meshes will be converted to hair curves.
* [Transfer To Hair](Import_Import_.._Setup_Morphs_Transfer_Shapekeys): Transfer shapekeys from character mesh to hair meshes.
* [Transfer To Geografts](Import_Import_.._Setup_Morphs_Transfer_Shapekeys): Transfer shapekeys from character mesh to geografts.
* [Transfer To Clothes](Import_Import_.._Setup_Morphs_Transfer_Shapekeys): Transfer shapekeys from character mesh to clothes meshes.
* [Merge Geografts](Import_Import_.._Setup_Finishing_Merge_Geografts): Merge selected geografts to active object. Shapekeys are always transferred first.
    * Merge UV Layers: Merge active render UV layers of all meshes.
    * Keep Original Meshes: Keep the original mesh and geografts in separate collections.
* [Make All Bones Posable](Import_Import_.._Setup_Finishing_Make_All_Bones_Posable): Add an extra layer of driven bones, to make them posable.
* [Final Optimizations](Import_Import_.._Setup_Finishing_Final_Optimizations): Make final optimizations to the rig and mesh.

![easy2.png](images/1844696323-easy2.png)

Using the settings above, Aiko is imported, with a single armature controlling both body, hair and clothes. Eye-lashes and geografts have been merged with the main mesh. In the DAZ Importer tab panels for controlling Expressions and FACS appear, since those where the kind of morphs selected above.

![easy3.png](images/3295031203-easy3.png)

Both the character itself and the clothes have corrective shapekeys, since the JCMs and Transfer Shapekeys options were enabled.

![easy4.png](images/3264597345-easy4.png)

In the Easy Import options, we can select the kind of morphs that we want to include. However, the options only include standard morphs, which are supplied by DAZ as part of the DAZ Studio distribution. We may want to add other morphs to the character, made by DAZ or by other vendors, or we may want to add morphs to clothes or geografts. Such custom morphs can be added during Easy Import, if we include a link to a file with [favorite morphs](Import_Import_https:__diffeomorphic.blogspot.com_2021_05_morph-presets-and-easy-import.html). Such a file can be specified in the field just below the Easy Import DAZ button. This option is located here because a file selector can not be opened from within another file selector.

![easy5.png](images/610080795-easy5.png)

Now we import Aiko again with some other options. When Use Favorite Morphs is enabled, the file path to the favorite morphs appear, without the folder button to the right this time. Also the individual standard morphs have disappeared. We set the Rig Type to MHX and the Mannequin Type to All.

![easy6.png](images/3477020004-easy6.png)

This time Aiko is controlled by the MHX rig. The mesh appears dirty because of the mannequin meshes. The morphs specified by the favorite morphs file appear in the panel, both standard and custom morphs.

![easy7.png](images/332498743-easy7.png)

Here are some of the custom morphs.

![easy8.png](images/459396416-easy8.png)

The mannequin is a collection meshes that are parented to the individual bones instead of an armature modifier and vertex groups. It can be used for rough posing since it has better performance in the viewport.