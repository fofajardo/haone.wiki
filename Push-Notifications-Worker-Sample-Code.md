```
export default {
  async scheduled(event, env, ctx) {
    const sites = [
        // Insert your deployment URLs here as strings.
    ];

    const tasks = sites.map(async (site) => {
      const url = `${site}/api/tasks/cron?secret=${env.CRON_SECRET}`;
      console.log(`[Cron] Triggering: ${url}`);
      try {
        const resp = await fetch(url);
        return { site, status: resp.status };
      } catch (e) {
        return { site, error: e.message };
      }
    });

    const results = await Promise.all(tasks);
    console.log("[Cron] All tasks finished:", results);
  },
};
```