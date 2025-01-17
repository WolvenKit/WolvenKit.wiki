# SFDataGrid

Wolvenkit is heavily relying on SFDataGrid. We do not like it because it sucks, but it sucks **less** than anything else we have looked at, which tells you everything that you need to know about data grids under WPF.

TODO: Write a real text here

## Filtering
The default filter for SFDataGrid is powerful, but for quick and dirty text searches, it's an UX nightmare (this has already been clicked on): 
![image](https://github.com/user-attachments/assets/e8971b71-d2f6-4ce9-8ffc-6c13ff6c5177)

Consider using the [Filter Row](https://help.syncfusion.com/wpf/datagrid/filterrow) instead (see [PR 2204](https://github.com/WolvenKit/WolvenKit/pull/2204) for an implementation):

![image](https://github.com/user-attachments/assets/c8a45620-1196-4ed9-86c8-86b35e49e603)
```xml
                  <syncfusion:GridTemplateColumn
                    <!-- more properties here -->
                    AllowFiltering="True"
                    MappingName="Name"                       <!-- This is the data field name for the VALUE -->
                    UseBindingValue="True"                   <!-- Tells the filter to use another field instead -->
                    ValueBinding="{Binding Path=FullText}"   <!-- If we're filtering, we're using this field -->
                    FilterRowEditorType="TextBox"            <!-- It's a text filter (we can also filter for numeric etc) -->
                    FilterRowCondition="Contains"            <!-- By default, this is set to equal, which is rather useless -->
                    ImmediateUpdateColumnFilter="True">      <!-- Triggers an instant update (instead of requiring confirmation with Enter) -->

```
