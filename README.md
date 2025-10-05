
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class GalacticGame : MonoBehaviour
{
    // === POSTAĆ GRACZA ===
    public class AlienCharacter
    {
        public string characterName = "Xelari";
        public int influenceLevel = 0;
        public List<string> powers = new List<string>();
        public List<string> mutations = new List<string>();

        public void ModifyBody(string mutation)
        {
            mutations.Add(mutation);
            Debug.Log($"{characterName} zyskał mutację: {mutation}");
        }

        public void GainPower(string power)
        {
            powers.Add(power);
            Debug.Log($"{characterName} zdobył moc: {power}");
        }

        public void GainInfluence(int amount)
        {
            influenceLevel += amount;
            Debug.Log($"Poziom wpływu: {influenceLevel}");
        }
    }

    // === PLANETY ===
    public class Planet
    {
        public string planetName;
        public string biomeType;
        public bool isHostile;

        public Planet(string name, string biome, bool hostile)
        {
            planetName = name;
            biomeType = biome;
            isHostile = hostile;
        }

        public void Explore()
        {
            Debug.Log($"Zwiedzasz planetę {planetName} ({biomeType})");
            if (isHostile) Debug.Log("Uwaga! Planeta jest wroga.");
        }
    }

    // === FRAKCJE I POLITYKA ===
    public class Faction
    {
        public string name;
        public int reputation;
        public bool isRuling;
        public bool isAlliedWithPlayer;

        public Faction(string name, bool isRuling = false)
        {
            this.name = name;
            reputation = Random.Range(20, 80);
            this.isRuling = isRuling;
            this.isAlliedWithPlayer = false;
        }

        public void ChangeReputation(int amount)
        {
            reputation += amount;
            reputation = Mathf.Clamp(reputation, 0, 150);
            Debug.Log($"Reputacja {name}: {reputation}");
        }

        public void AttemptCoup()
        {
            if (reputation > 100)
            {
                isRuling = true;
                Debug.Log($"{name} przejęła Tron Galaktyczny!");
            }
        }

        public void BetrayPlayer()
        {
            if (isAlliedWithPlayer && reputation < 30)
            {
                isAlliedWithPlayer = false;
                Debug.Log($"{name} zdradziła gracza!");
            }
        }
    }

    public class GalacticCouncil
    {
        public List<Faction> factions = new List<Faction>();

        public void VoteOnLaw(string lawName)
        {
            int votesFor = 0;
            int votesAgainst = 0;

            foreach (Faction f in factions)
            {
                bool vote = f.reputation > 50;
                if (vote) votesFor++; else votesAgainst++;
                Debug.Log($"{f.name} głosuje {(vote ? "ZA" : "PRZECIW")} ustawie: {lawName}");
            }

            string result = votesFor > votesAgainst ? "Przyjęta" : "Odrzucona";
            Debug.Log($"Ustawa '{lawName}' została: {result}");
        }
    }

    // === WALKA I MOCE ===
    public class CombatStats
    {
        public int health = 100;
        public int attackPower = 20;
        public int defense = 10;

        public void TakeDamage(int damage)
        {
            int finalDamage = Mathf.Max(damage - defense, 0);
            health -= finalDamage;
            Debug.Log($"Obrażenia: {finalDamage}, zdrowie: {health}");
        }

        public bool IsAlive() => health > 0;
    }

    public class Power
    {
        public string name;
        public int bonusDamage;

        public Power(string name, int bonusDamage)
        {
            this.name = name;
            this.bonusDamage = bonusDamage;
        }

        public void Use(CombatStats target)
        {
            Debug.Log($"Użyto mocy: {name}");
            target.TakeDamage(bonusDamage);
        }
    }

    public class CombatSystem
    {
        public void Attack(CombatStats attacker, CombatStats defender)
        {
            Debug.Log("Atak!");
            defender.TakeDamage(attacker.attackPower);
            if (!defender.IsAlive()) Debug.Log("Wróg pokonany!");
        }
    }

    // === AI NPC ===
    public class NPC
    {
        public string name;
        public int trustLevel = 50;

        public void ReactToPlayer(int influence)
        {
            trustLevel += influence / 2;
            string reaction = trustLevel > 70 ? "Zaufanie rośnie." : "Nieufność.";
            Debug.Log($"{name} reaguje: {reaction}");
        }
    }

    // === MISJE ===
    public class Mission
    {
        public string title;
        public string description;
        public int rewardInfluence;

        public Mission(string title, string description, int reward)
        {
            this.title = title;
            this.description = description;
            this.rewardInfluence = reward;
        }

        public void Complete(AlienCharacter player)
        {
            player.GainInfluence(rewardInfluence);
            Debug.Log($"Misja ukończona: {title} – Nagroda: {rewardInfluence} wpływu");
        }
    }

    // === UI ===
    public class UIManager : MonoBehaviour
    {
        public Text planetInfo;
        public Button exploreButton;
        public Planet currentPlanet;

        void Start()
        {
            exploreButton.onClick.AddListener(() => currentPlanet.Explore());
        }

        public void UpdatePlanetInfo()
        {
            planetInfo.text = $"Planeta: {currentPlanet.planetName}\nBiome: {currentPlanet.biomeType}";
        }
    }

    // === MAPA GALAKTYKI ===
    public class GalaxyMap
    {
        public List<Planet> planets = new List<Planet>();

        public void Initialize()
        {
            planets.Add(new Planet("Zarion", "Cybernetyczny", false));
            planets.Add(new Planet("Thalora", "Biomutacje", true));
            planets.Add(new Planet("Virex", "Polityczny", false));
            planets.Add(new Planet("Noxis", "Wygnani", true));
        }

        public void ShowMap()
        {
            foreach (Planet p in planets)
            {
                Debug.Log($"🌍 {p.planetName} – Biome: {p.biomeType}, Wroga: {p.isHostile}");
            }
        }
    }

    // === GAME MANAGER ===
    void Start()
    {
        AlienCharacter player = new AlienCharacter();
        player.characterName = "Xelari";
        player.GainPower("Telekineza");
        player.ModifyBody("Bioluminescencja");
        player.GainInfluence(40);

        Faction royals = new Faction("Dom Królewski", true);
        Faction rebels = new Faction("Rebelianci Thalory");
        GalacticCouncil council = new GalacticCouncil();
        council.factions.Add(royals);
        council.factions.Add(rebels);

        council.VoteOnLaw("Dekret o mutacjach");
        rebels.AttemptCoup();
        royals.BetrayPlayer();

        CombatStats enemy = new CombatStats();
        Power telekinesis = new Power("Telekineza", 30);
        telekinesis.Use(enemy);

        NPC ambassador = new NPC { name = "Ambasador Virex" };
        ambassador.ReactToPlayer(player.influenceLevel);

        Mission mission = new Mission("Ziarno wpływu", "Przekonaj ambasadora do wsparcia.", 20);
        mission.Complete(player);

        GalaxyMap map = new GalaxyMap();
        map.Initialize();
        map.ShowMap();
    }
}
