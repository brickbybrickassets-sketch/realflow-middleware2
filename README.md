const GHL_BASE = 'https://rest.gohighlevel.com/v1';

async function ghlRequest(endpoint, apiKey) {
  const response = await fetch(`${GHL_BASE}${endpoint}`, {
    headers: {
      'Authorization': `Bearer ${apiKey}`,
      'Content-Type': 'application/json'
    }
  });
  if (!response.ok) {
    const text = await response.text();
    throw new Error(`GHL API error ${response.status}: ${text}`);
  }
  return response.json();
}

export default async function handler(req, res) {
  res.setHeader('Access-Control-Allow-Origin', '*');
  res.setHeader('Access-Control-Allow-Methods', 'GET, POST, PUT, OPTIONS');
  res.setHeader('Access-Control-Allow-Headers', 'Content-Type, x-api-key');

  if (req.method === 'OPTIONS') return res.status(200).end();

  const apiKey = req.headers['x-api-key'];
  const path = req.query.path || '';

  if (!path) {
    return res.status(200).json({ status: 'RealFlow middleware running', version: '2.0' });
  }

  if (!apiKey) return res.status(401).json({ error: 'Missing API key' });

  try {
    if (path === 'pull-all') {
      const [contactsData, oppsData] = await Promise.all([
        ghlRequest('/contacts/?limit=100', apiKey),
        ghlRequest('/opportunities/search?limit=100', apiKey)
      ]);
      const contacts = contactsData.contacts || [];
      const enriched = await Promise.allSettled(
        contacts.slice(0, 20).map(async (c) => {
          try {
            const notes = await ghlRequest(`/contacts/${c.id}/notes`, apiKey);
            return { ...c, contactNotes: notes.notes || [] };
          } catch { return { ...c, contactNotes: [] }; }
        })
      );
      const enrichedContacts = [
        ...enriched.map((r, i) => r.status === 'fulfilled' ? r.value : contacts[i]),
        ...contacts.slice(20)
      ];
      return res.status(200).json({
        contacts: enrichedContacts,
        totalContacts: contactsData.total || enrichedContacts.length,
        opportunities: oppsData.opportunities || [],
        totalOpportunities: oppsData.total || 0,
        pulledAt: new Date().toISOString()
      });
    }

    if (path === 'contacts') {
      const data = await ghlRequest('/contacts/?limit=100', apiKey);
      return res.status(200).json(data);
    }

    if (path === 'opportunities') {
      const data = await ghlRequest('/opportunities/search?limit=100', apiKey);
      return res.status(200).json(data);
    }

    if (path.startsWith('contacts/') && path.endsWith('/notes')) {
      const id = path.split('/')[1];
      if (req.method === 'POST') {
        const response = await fetch(`${GHL_BASE}/contacts/${id}/notes`, {
          method: 'POST',
          headers: { 'Authorization': `Bearer ${apiKey}`, 'Content-Type': 'application/json' },
          body: JSON.stringify(req.body)
        });
        const data = await response.json();
        return res.status(200).json(data);
      }
      const data = await ghlRequest(`/contacts/${id}/notes`, apiKey);
      return res.status(200).json(data);
    }

    if (path.startsWith('contacts/')) {
      const id = path.split('/')[1];
      const data = await ghlRequest(`/contacts/${id}`, apiKey);
      return res.status(200).json(data);
    }

    return res.status(404).json({ error: 'Unknown endpoint' });

  } catch (e) {
    return res.status(500).json({ error: e.message });
  }
}
