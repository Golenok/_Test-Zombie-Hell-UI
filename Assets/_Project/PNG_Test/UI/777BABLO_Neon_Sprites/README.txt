BABLO NEON UNITY SPRITES

For each element there are three files:
- NAME.png = crisp original sprite
- NAME_Glow.png = separate transparent glow layer (place behind original)
- NAME_Neon.png = sprite with glow already composited

The glow is a stylized cyan/blue + amber halo. To use in Unity UI:
1. Import PNGs, Texture Type = Sprite (2D and UI).
2. Put NAME_Glow below NAME in the Canvas hierarchy.
3. Keep the crisp original sprite above the glow.
4. For a stronger halo, duplicate the Glow Image, enlarge it slightly and lower alpha.

The sprite sheet source is included. Armor is not included.
