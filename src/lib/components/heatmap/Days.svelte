<script lang="ts">
  import type { HistoryByDay } from "../../utils/chrome-api";
  import type { Attachment } from "svelte/attachments";
  import "./heatmap.css";

  let {
    data,
    loading = false,
    selectedMoments,
    onToggleMoment,
  }: {
    data: HistoryByDay;
    loading?: boolean;
    selectedMoments: string[];
    onToggleMoment: (date: string) => void;
  } = $props();

  type WeekData = {
    dayName: string;
    days: {
      date: string;
      level: number;
      count: number;
      monthGap?: "start" | "end";
    }[];
  };

  // Months fit together like puzzle pieces: in a week that starts a new month,
  // the old month's days keep a gap after them and the new month's days a gap
  // before them, so every row has exactly one gap at the month boundary.
  function monthGap(date: Temporal.PlainDate): "start" | "end" | undefined {
    const monday = date.subtract({ days: date.dayOfWeek - 1 });
    const sunday = monday.add({ days: 6 });
    if (monday.day !== 1 && monday.month === sunday.month) return undefined;
    return date.month === sunday.month ? "start" : "end";
  }

  function organizeCalendar(historyByDay: HistoryByDay) {
    const sortedDates = Object.keys(historyByDay).toSorted();
    if (sortedDates.length === 0) return { weeks: [], months: [] };

    // Find max count for level calculation
    const maxCount = Math.max(
      ...Object.values(historyByDay).map((items) => items.length),
    );

    // Organize by weeks (Mon-Sun) - localized
    const dayNames = Array.from({ length: 7 }, (_, i) => {
      const date = new Temporal.PlainDate(2024, 1, 1 + i); // Jan 1, 2024 is a Monday
      return date.toLocaleString(undefined, { weekday: "short" });
    });
    const weeks: WeekData[] = dayNames.map((dayName) => ({
      dayName,
      days: [],
    }));

    // Fill in the days
    sortedDates.forEach((dateKey) => {
      const date = Temporal.PlainDate.from(dateKey);
      const rowIndex = date.dayOfWeek - 1; // Monday-Sunday (0-6)

      const count = historyByDay[dateKey].length;
      const level =
        maxCount === 0 ? 0 : Math.min(4, Math.ceil((count / maxCount) * 4));

      weeks[rowIndex].days.push({
        date: dateKey,
        level,
        count,
        monthGap: monthGap(date),
      });
    });

    // Calculate month headers with colspan
    const months: { name: string; span: number }[] = [];
    if (weeks[0].days.length === 0) return { weeks, months };

    let currentMonth = "";
    let weekCount = 0;

    weeks[0].days.forEach((day) => {
      const monthName = Temporal.PlainDate.from(day.date).toLocaleString(
        undefined,
        {
          month: "short",
        },
      );
      if (monthName !== currentMonth) {
        if (currentMonth) {
          months.push({ name: currentMonth, span: weekCount });
        }
        currentMonth = monthName;
        weekCount = 1;
      } else {
        weekCount++;
      }
    });

    if (currentMonth) {
      months.push({ name: currentMonth, span: weekCount });
    }

    return { weeks, months };
  }

  const calendarData = $derived(organizeCalendar(data));
  const weeks = $derived(calendarData.weeks);
  const months = $derived(calendarData.months);

  const scrollRight: Attachment = (element) => {
    element.scrollLeft = element.scrollWidth;
  };
</script>

{#if weeks.length === 0}
  <p>No history data available to display the heatmap.</p>
{:else}
  <div
    class={["heatmap", { loading }]}
    aria-busy={loading}
    inert={loading}
    {@attach scrollRight}
  >
    <table>
      <thead>
        <tr>
          <th></th>
          {#each months as month}
            <th colspan={month.span}>{month.name}</th>
          {/each}
        </tr>
      </thead>
      <tbody>
        {#each weeks as week, row}
          <tr>
            <th>{week.dayName}</th>
            {#each week.days as day, column}
              <td data-month-gap={day.monthGap}>
                <button
                  data-level={day.level}
                  data-date={day.date}
                  data-selected={selectedMoments.includes(day.date)}
                  style:--wave={column + row}
                  aria-label={`Toggle moment for ${day.date}`}
                  disabled={day.count === 0 &&
                    !selectedMoments.includes(day.date)}
                  onclick={() => onToggleMoment(day.date)}
                  onkeydown={(e) => {
                    if (e.key === "Enter" || e.key === " ") {
                      e.preventDefault();
                      onToggleMoment(day.date);
                    }
                  }}
                  interestfor={`popover-${day.date}`}
                ></button>
                <div id={`popover-${day.date}`} popover>
                  <div class="count">{day.count} visits</div>
                  <div class="moment">{day.date}</div>
                </div>
              </td>
            {/each}
          </tr>
        {/each}
      </tbody>
    </table>
  </div>
{/if}
