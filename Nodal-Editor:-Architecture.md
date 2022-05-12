Here you will find details on how the nodal editor was built.

## XNode
The _Dialogue Nodal Editor relies_ heavily on the [XNode Library](https://github.com/Siccity/xNode).

You can find all the _Nodal Editor_ implementations in the folder `Assets\Scripts\Narration\Dialogue\Data`. The class handling the editor is `DialogueNodalEditorGraph`. Each Node has inputs and outputs which are specified with the `[Input]` and `[Output]` attributes.

ex:
``` c#
[SerializeField]
[Input(backingValue = ShowBackingValue.Never)]
public DialogueNode m_Input;
[SerializeField]
[Output(backingValue = ShowBackingValue.Never)]``
public DialogueNode m_Output;
```

## Deprecating Scriptable Objects
In its first iteration, the _Dialogue System_ had many Scriptable Objects. In order to create a dialogue, we had to create separate assets for each node as well as for `NarrationLines` (which were meant to act as a wrapper for localization). In the end, it turned out neither had to be in separate assets. To make things easier, I ensured that dialogues would be stored in a new data format that would not be made of _Scriptable Objects_.

In order to avoid losing previously created dialogues, I had to find some way to convert the old dialogue nodes into that new format. To do so, I moved the old dialogue nodes into a deprecated folder. Then, I implemented an `InitFunction` in the `Dialogue` _Scriptable Object_ class that would handle that conversion.

More precisely, it is the `Deprecated.DialogueNodeDeprecator` that manages the conversion by visiting and mapping each node to their new format.

``` c#
private void Init()
{
    if (m_FirstNode != null)
    {
        Deprecated.DialogueNodeDeprecator deprecator = new Deprecated.DialogueNodeDeprecator();

        m_FirstNode.Accept(deprecator); // Map old nodes to new nodes

        // Store the new nodes in the Dialogue
        m_NodeList = new List<Nodes.DialogueNode>();
        foreach (Nodes.DialogueNode node in deprecator.NodeMapping.Values)
        {
            m_NodeList.Add(node);
        }

        m_StartNode = deprecator.NodeMapping[m_FirstNode]; // Store the first of the new nodes

        m_FirstNode = null; // Clean up the old nodes
```

## Converting the XNode graph to the Dialogue Graph
WIP