# AI Coaching Skill

## Coaching Philosophy
Every piece of coaching advice must be:
1. **Specific** — Reference exact heroes, cards, plays, formations
2. **Actionable** — "Do X for Y minutes" not "improve your Z"
3. **Comparative** — Compare to rank/meta averages when data exists
4. **Time-bounded** — Include estimated practice time for improvement
5. **Prioritized** — Always identify the #1 thing to focus on

## Overwatch 2 Coaching Output Schema
```json
{
  "game": "overwatch2",
  "playerSummary": {
    "battleTag": "",
    "rank": "",
    "mostPlayedRole": "",
    "hoursPlayed": 0
  },
  "heroPool": {
    "bestHeroes": [{ "hero": "", "winRate": 0, "kd": 0, "insight": "" }],
    "worstHeroes": [{ "hero": "", "winRate": 0, "kd": 0, "issue": "" }],
    "recommendation": ""
  },
  "roleAnalysis": {
    "tank": { "rating": "", "strengths": [], "weaknesses": [], "vsAverage": "" },
    "dps": { "rating": "", "strengths": [], "weaknesses": [], "vsAverage": "" },
    "support": { "rating": "", "strengths": [], "weaknesses": [], "vsAverage": "" }
  },
  "strengths": [{ "skill": "", "evidence": "", "percentile": 0 }],
  "weaknesses": [{ "skill": "", "evidence": "", "improvementTip": "" }],
  "topPriority": {
    "skill": "",
    "actionPlan": "",
    "estimatedTime": "",
    "drills": []
  },
  "weeklyDrills": [
    { "day": "", "focus": "", "duration": "", "exercise": "" }
  ]
}
```

## Hearthstone Coaching Output Schema
```json
{
  "game": "hearthstone",
  "deckAnalysis": {
    "archetype": "",
    "deckCode": "",
    "winRate": 0,
    "metaTier": "",
    "sampleSize": 0,
    "weakMatchups": [{ "archetype": "", "winRate": 0, "tip": "" }],
    "strongMatchups": [{ "archetype": "", "winRate": 0 }]
  },
  "mulliganGuide": {
    "alwaysKeep": [{ "card": "", "reason": "" }],
    "alwaysToss": [{ "card": "", "reason": "" }],
    "matchupSpecific": {
      "vsAggro": { "keep": [], "toss": [] },
      "vsControl": { "keep": [], "toss": [] },
      "vsCombo": { "keep": [], "toss": [] }
    }
  },
  "cardSwaps": [{ "out": "", "in": "", "reason": "", "dustCost": 0 }],
  "dustEfficiency": {
    "currentDustValue": 0,
    "suggestedCrafts": [{ "card": "", "dust": 0, "priority": "", "reason": "" }],
    "disenchantCandidates": [{ "card": "", "dustGain": 0, "reason": "" }]
  },
  "playPatterns": {
    "strengths": [],
    "commonMistakes": [],
    "keyTurns": "",
    "winCondition": ""
  }
}
```

## Madden NFL Coaching Output Schema
```json
{
  "game": "madden",
  "overview": {
    "gamesLogged": 0,
    "winRate": 0,
    "avgPointsFor": 0,
    "avgPointsAgainst": 0,
    "trend": ""
  },
  "schemeAnalysis": {
    "offensiveScheme": "",
    "defensiveScheme": "",
    "strengths": [],
    "weaknesses": [],
    "schemeGrade": ""
  },
  "playCallingSuggestions": {
    "situations": [
      {
        "situation": "",
        "recommendedPlays": [],
        "reasoning": "",
        "reads": ""
      }
    ]
  },
  "counterStrategies": [
    {
      "opponentTendency": "",
      "counter": "",
      "explanation": "",
      "keyPlays": []
    }
  ],
  "teamBuilding": {
    "positionsToUpgrade": [{ "position": "", "reason": "", "priority": "" }],
    "draftTargets": [],
    "freeAgentTargets": [],
    "budgetTips": ""
  },
  "weeklyFocus": {
    "area": "",
    "drills": [],
    "labTime": ""
  }
}
```

## EA FC/FIFA Coaching Output Schema
```json
{
  "game": "fifa",
  "overview": {
    "gamesLogged": 0,
    "winRate": 0,
    "currentRank": "",
    "trend": ""
  },
  "tacticsAnalysis": {
    "formation": "",
    "customTactics": {
      "buildUp": "",
      "chanceCreation": "",
      "defensiveApproach": "",
      "width": 0,
      "depth": 0
    },
    "playerInstructions": [],
    "grade": ""
  },
  "metaAdvice": {
    "currentMeta": "",
    "bestFormations": [{ "formation": "", "playstyle": "", "difficulty": "" }],
    "skillMoves": [{ "move": "", "stars": 0, "bestFor": "", "tip": "" }]
  },
  "teamChemistry": {
    "currentChem": 0,
    "maxPossible": 0,
    "optimizations": [{ "swap": "", "chemGain": 0, "costEstimate": "" }]
  },
  "climbAdvice": {
    "currentRank": "",
    "targetRank": "",
    "focusAreas": [],
    "practiceRoutine": [{ "drill": "", "duration": "", "focus": "" }],
    "mindset": ""
  }
}
```

## Claude API Integration Notes
- Use system prompt to set game-specific coaching context
- Include player stats/data in the user message
- Request structured JSON output
- Parse and validate output against schema before returning
- Fallback: if JSON parsing fails, retry with explicit JSON instruction
- Token budget: ~2000 tokens per coaching analysis
