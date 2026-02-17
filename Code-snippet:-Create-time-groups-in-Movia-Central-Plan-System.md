```cs
using System.Text.Json.Serialization;

// --- Input models (Plan API) ---

public record CallResponse(
    int LineId,
    string Direction,
    string ServiceJourneyId,
    string JourneyPatternId,
    string? ArrivalTime,
    string? DepartureTime,
    string DayTypeId,
    List<string> DaysOfWeek
);

// --- Output models (DOT Web API) ---

public record DepartureBoardResponse(
    string LineRef,
    string LineDirectionRef,
    int FromStopPointId,
    int ToStopPointId,
    string Date,
    int DayType,
    List<TimeGroup> TimeGroups
);

public record TimeGroup(
    string Label,
    int DayType,
    List<string> Departures
);

// --- Transformer ---

public static class DepartureBoardTransformer
{
    public static DepartureBoardResponse Transform(
        List<CallResponse> calls,
        string lineRef,
        string lineDirectionRef,
        int fromStopPointId,
        int toStopPointId,
        string date)
    {
        // 1. Assign incrementing dayType based on distinct daysOfWeek
        var dayTypeMap = new Dictionary<string, int>();
        var dayTypeCounter = 0;

        foreach (var call in calls)
        {
            var key = GetDaysOfWeekKey(call.DaysOfWeek);
            if (!dayTypeMap.ContainsKey(key))
            {
                dayTypeMap[key] = ++dayTypeCounter;
            }
        }

        // 2. Parse each call into (dayType, hour, minute)
        var parsed = calls
            .Where(c => c.DepartureTime is not null)
            .Select(c =>
            {
                var time = TimeOnly.Parse(c.DepartureTime!);
                var dayType = dayTypeMap[GetDaysOfWeekKey(c.DaysOfWeek)];
                return new { DayType = dayType, Hour = time.Hour, Minute = time.ToString("mm") };
            })
            .OrderBy(x => x.DayType)
            .ThenBy(x => x.Hour)
            .ThenBy(x => x.Minute)
            .ToList();

        // 3. Group by (dayType, hour) → sorted distinct minutes
        var hourGroups = parsed
            .GroupBy(x => (x.DayType, x.Hour))
            .Select(g => new
            {
                g.Key.DayType,
                g.Key.Hour,
                Departures = g.Select(x => x.Minute).Distinct().OrderBy(m => m).ToList()
            })
            .OrderBy(x => x.DayType)
            .ThenBy(x => x.Hour)
            .ToList();

        // 4. Merge consecutive hours with identical departures
        //    and same dayType into time groups
        var timeGroups = new List<TimeGroup>();

        for (var i = 0; i < hourGroups.Count; i++)
        {
            var startHour = hourGroups[i].Hour;
            var endHour = startHour;
            var departures = hourGroups[i].Departures;
            var dayType = hourGroups[i].DayType;

            while (i + 1 < hourGroups.Count
                && hourGroups[i + 1].DayType == dayType
                && hourGroups[i + 1].Hour == endHour + 1
                && hourGroups[i + 1].Departures.SequenceEqual(departures))
            {
                endHour = hourGroups[++i].Hour;
            }

            var label = startHour == endHour
                ? startHour.ToString("D2")
                : $"{startHour:D2}-{endHour:D2}";

            timeGroups.Add(new TimeGroup(label, dayType, departures));
        }

        // Use the first (lowest) dayType as the top-level dayType
        var primaryDayType = timeGroups.FirstOrDefault()?.DayType ?? 1;

        return new DepartureBoardResponse(
            lineRef,
            lineDirectionRef,
            fromStopPointId,
            toStopPointId,
            date,
            primaryDayType,
            timeGroups
        );
    }

    private static string GetDaysOfWeekKey(List<string> daysOfWeek) =>
        string.Join(",", daysOfWeek.OrderBy(d => d, StringComparer.OrdinalIgnoreCase));
}
```