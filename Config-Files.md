# Config.json
### Default File
```json
{
  "debug": false,
  "implemented_only": true,
  "allow_invalid_species": false,
  "blacklist": {
    "species": [],
    "label": [],
    "generation": []
  }
}
```
### Config Sections
- "debug": `boolean`  
`Displays additional debug information in the console.`
- "implemented_only": `boolean`  
`Toggles if pokedex progress should only count pokemon marked as "implemented".`
- "allow_invalid_species": `boolean`  
`Toggles if invalid species IDs should count towards the pokedex total.`  

**Blacklist**  
- "species": `list of strings`  
`A list of species that will not count towards pokedex completion. In the format 'cobblemon:bulbasaur'`
- "label": `list of strings`  
`A list of labels where if a species contains that label it will not count towards pokedex completion. Ex. "legendary"`
- "generation": `list of strings`  
`A list of generations where included generations will not count towards pokedex completion. Ex "gen1", "gen5"`