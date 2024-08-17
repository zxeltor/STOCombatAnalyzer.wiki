
`
/// <summary>
///     The total amount of damage for this event/ability type by the player.
/// </summary>
public double Damage { get; private set; }

/// <summary>
///     Damage per second for this event/ability type by the player.
/// </summary>
public double Dps { get; private set; }

/// <summary>
///     The total amount of heals for this event/ability type by the player.
/// </summary>
public double Heals { get; private set; }

/// <summary>
///     Heals per second for this event/ability type by the player.
/// </summary>
public double Hps { get; private set; }

/// <summary>
///     The highest damage hit for this event/ability type by the player.
/// </summary>
public double MaxDamageHit { get; private set; }

/// <summary>
///     The total amount of damage to the hull of a ship (or player HP), for this event/ability type by the player.
/// </summary>
public double HullDamage { get; private set; }

/// <summary>
///     The total amount of shield damage done by this event/ability type by the player.
/// </summary>
public double ShieldDamage { get; private set; }

/// <summary>
///     The total number of attacks of this event/ability type by the player.
/// </summary>
public int Attacks { get; private set; }

/// <summary>
///     The total number of kill of this event/ability type by the player.
/// </summary>
public int Kills { get; private set; }

/// <summary>
///     The critical hit chance achieved for this event/ability type by the player.
/// </summary>
public double CriticalPercentage { get; private set; }

/// <summary>
///     The flank hit chance achieved for this event/ability type by the player.
/// </summary>
public double FlankPercentage { get; private set; }
`