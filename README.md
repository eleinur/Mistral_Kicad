# Mistral_Kicad

Projects and schematic files created with KiCad.

## Monostable LM555

Schéma KiCad 9 du monostable basé sur un LM555/NE555 : [Monostable_LM555.kicad_sch](Monostable_LM555/Monostable_LM555.kicad_sch).

- Alimentation : +5 V.
- Temporisation : R1 = 10 kΩ et C1 = 10 µF, soit `t = 1,1 × R1 × C1 ≈ 0,11 s`.
- Déclenchement : SW1 vers GND, avec R2 = 10 kΩ en pull-up.
- Broche de contrôle : C2 = 10 nF vers GND.
- Découplage d’alimentation : C3 = 100 nF.
- La sortie HIGH dure pendant `t` après un déclenchement sur SW1.
