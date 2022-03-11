example example

```ts
// This example greets players with an on-screen notification once Foundry
// has finished its initial loading

const effects = [
    { id: "dead",        label: "Dead",          icon: "icons/svg/skull.svg" },
    { id: "unconscious", label: "Unconscious",   icon: "icons/svg/unconscious.svg" },
    { id: "sleep",       label: "Asleep",        icon: "icons/svg/sleep.svg" },
    { id: "stun",        label: "Stunned",       icon: "icons/svg/daze.svg" },
    { id: "prone",       label: "Prone",         icon: "icons/svg/falling.svg" },
    { id: "restrain",    label: "Restrained",    icon: "icons/svg/net.svg" },
    { id: "paralysis",   label: "Paralyzed",     icon: "icons/svg/paralysis.svg" },
    { id: "fly",         label: "Flying",        icon: "icons/svg/wing.svg" },
    { id: "blind",       label: "Blinded",       icon: "icons/svg/blind.svg" },
    { id: "deaf",        label: "Deaf",          icon: "icons/svg/deaf.svg" },
    { id: "silence",     label: "Silenced",      icon: "icons/svg/silenced.svg" },
    { id: "fear",        label: "Frightened",    icon: "icons/svg/terror.svg" },
    { id: "burning",     label: "Burning",       icon: "icons/svg/fire.svg" },
    { id: "frozen",      label: "Frozen",        icon: "icons/svg/frozen.svg" },
    { id: "shock",       label: "Shocked",       icon: "icons/svg/lightning.svg" },
    { id: "corrode",     label: "Corroding",     icon: "icons/svg/acid.svg" },
    { id: "bleeding",    label: "Bleeding",      icon: "icons/svg/blood.svg" },
    { id: "disease",     label: "Diseased",      icon: "icons/svg/biohazard.svg" },
    { id: "poison",      label: "Poisoned",      icon: "icons/svg/poison.svg" },
    { id: "radiation",   label: "Radioactive",   icon: "icons/svg/radiation.svg" },
    { id: "regen",       label: "Regenerating",  icon: "icons/svg/regen.svg" },
    { id: "degen",       label: "Degenerating",  icon: "icons/svg/degen.svg" },
    { id: "upgrade",     label: "Empowered",     icon: "icons/svg/upgrade.svg" },
    { id: "downgrade",   label: "Weakened",      icon: "icons/svg/downgrade.svg" },
    { id: "target",      label: "Targeted",      icon: "icons/svg/target.svg" },
    { id: "eye",         label: "Marked",        icon: "icons/svg/eye.svg" },
    { id: "curse",       label: "Cursed",        icon: "icons/svg/sun.svg" },
    { id: "bless",       label: "Blessed",       icon: "icons/svg/angel.svg" },
    { id: "fireShield",  label: "Fire Shield",   icon: "icons/svg/fire-shield.svg" },
    { id: "coldShield",  label: "Ice Shield",    icon: "icons/svg/ice-shield.svg" },
    { id: "magicShield", label: "Magic Shield",  icon: "icons/svg/mage-shield.svg" },
    { id: "holyShield",  label: "Holy Shield",   icon: "icons/svg/holy-shield.svg" }
];

console.info("Running world script");
Hooks.on("commanderReady", () => {
    let { api, helpers } = game.modules.get('commander');

    api.register({
        name: "tae",
        description: "Token Active Effect",
        schema: "tae $effect",
        args: [{
            name: 'effect',
            type: 'string',
            suggestions: () => {
                //return Object.values(game.dnd5e.config.conditionTypes)
                //    .map(c => ({ content: c }));
                return effects
                    .map(c => ({ content: c.label }));
            },
        }],
        handler: async ({ effect }) => {
            if (game.canvas.tokens.controlled.length === 0) {
                ui.notifications.error('no token selected')
                return;
            }
            
            const ae = effects.find(e => e.label === effect);
            if(!ae) ui.notifications.error(`Could not find ActiveEffect from name '${effect}'`);
            const tokens = game.canvas.tokens.controlled
            for (let index = 0; index < tokens.length; index += 1) {
                await tokens[index].document.toggleActiveEffect({ id: ae.id, label: ae.label, icon: ae.icon })
            }
        }
    }, true);
});
```